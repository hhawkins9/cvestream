# Project Overview & Architecture

## 1. Problem Statement

Vulnerability intelligence is fragmented across multiple public sources, each answering a different question about risk. NVD provides severity assessments. CISA's KEV catalog tracks confirmed active exploitation. EPSS provides forward-looking exploitation probability. No single source provides a unified view, and consuming all three independently requires maintaining separate integrations with incompatible formats and update cadences.

cvestream solves this by ingesting all three sources, normalizing them into a relational model, and computing a composite risk score that surfaces which vulnerabilities actually warrant attention — not just which ones score highest on a single axis. The result is served through a RESTful API backed by a fully automated pipeline running on GCP free tier infrastructure managed through Terraform.

---

## 2. Data Sources

### 2.1 NVD — National Vulnerability Database (Primary)

The U.S. government's comprehensive CVE database. Every record in the pipeline flows through NVD first.

- **What it provides:** CVE records including descriptions, CVSS severity scores (multiple versions per CVE), affected products as CPE match strings, publication and modification timestamps, and references.
- **Data format:** Structured JSON via REST API 2.0.
- **Update cadence:** Continuous. The API supports querying by `lastModStartDate` / `lastModEndDate` for incremental pulls, so the pipeline only fetches what changed since the last run.
- **Access method:** Free, no authentication required. Rate-limited but sufficient for scheduled batch pulls.

### 2.2 CISA KEV — Known Exploited Vulnerabilities (Enrichment)

A curated catalog maintained by CISA of vulnerabilities confirmed to be actively exploited in the wild.

- **What it provides:** CVE IDs with confirmed exploitation status, the date CISA added them to the catalog, and a remediation due date for federal agencies.
- **Data format:** JSON feed, freely available.
- **Update cadence:** Irregular — updated as new exploited vulnerabilities are identified. The catalog is small enough (~1,200 entries as of mid-2025) to re-pull entirely on each run.
- **Access method:** Direct JSON download, no authentication.

### 2.3 EPSS — Exploit Prediction Scoring System (Enrichment)

A probabilistic model that predicts the likelihood of a CVE being exploited in the next 30 days.

- **What it provides:** An exploitation probability score (0–1) and a percentile ranking for every scored CVE.
- **Data format:** CSV download, freely available.
- **Update cadence:** Daily.
- **Access method:** Direct CSV download, no authentication.

### 2.4 Why Three Sources

Each source answers a different question about the same vulnerability. CVSS asks *how bad could it be?* — a static severity assessment of the vulnerability's technical characteristics. KEV asks *is anyone actually exploiting it right now?* — confirmed, real-world exploitation. EPSS asks *how likely is exploitation in the near future?* — a forward-looking predictive score.

No single source provides this composite view. A CVE with a CVSS score of 9.8 that nobody is exploiting and EPSS gives a 2% exploitation probability is a different priority than a CVE with a CVSS of 7.5 that's in the KEV catalog with an EPSS score of 0.95. The join across all three is what transforms raw vulnerability data into actionable risk intelligence, and it's the core value proposition of this pipeline.

---

## 3. Architecture Overview

### 3.1 System Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                         Data Sources                                │
│  ┌───────────┐      ┌───────────────┐      ┌──────────────────┐    │
│  │  NVD API  │      │  CISA KEV     │      │  EPSS (CSV)      │    │
│  │  (JSON)   │      │  (JSON feed)  │      │  (daily download)│    │
│  └─────┬─────┘      └──────┬────────┘      └────────┬─────────┘    │
└────────┼────────────────────┼───────────────────────┼──────────────┘
         │                    │                       │
         ▼                    ▼                       ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    Ingest Pipeline (Python)                          │
│                                                                     │
│  Fetch → Normalize → Validate → Enrich (join) → Compute risk score │
│                                                                     │
│  Runs on: Cloud Run (triggered by Cloud Scheduler)                  │
└──────────────────────────────┬──────────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────────┐
│                PostgreSQL (Compute Engine e2-micro)                  │
│                                                                     │
│  cves │ cvss_scores │ affected_products │ enrichments │ ingest_logs │
│                                                                     │
│  Always-on, self-hosted on free tier VM                             │
└──────────────────────────────┬──────────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    FastAPI Application (Cloud Run)                   │
│                                                                     │
│  /cves  /cves/{id}  /cves/trending  /cves/stats  /health           │
│                                                                     │
│  Swagger UI at /docs — interactive API exploration                  │
└─────────────────────────────────────────────────────────────────────┘
                               ▲
                               │
┌──────────────────────────────┴──────────────────────────────────────┐
│                    Cloud Scheduler                                   │
│  Triggers pipeline on defined schedule (1 of 3 free jobs)           │
└─────────────────────────────────────────────────────────────────────┘
```

### 3.2 Infrastructure Component Map

| Component | GCP Service | Free Tier Status | Notes |
|---|---|---|---|
| Database host | Compute Engine e2-micro | **Free** — 1 instance, US regions only | Runs self-hosted PostgreSQL, always-on |
| Persistent disk | Standard persistent disk | **Free** — 30 GB included | More than sufficient for CVE data volume |
| API hosting | Cloud Run | **Free** — 2M requests/month, 180K vCPU-sec | Containerized FastAPI (`cvestream-api`) |
| Pipeline hosting | Cloud Run | **Free** — shares the 2M requests/month | Containerized ingest job (`cvestream-pipeline`), a separate service from the API — see `02-infrastructure-plan.md` section 1.2 |
| Pipeline scheduling | Cloud Scheduler | **Free** — 3 jobs | Only need 1 job |
| Secret storage | Secret Manager | **Free** — 6 active versions, 10K access ops/month | DB credentials |
| Terraform state | Cloud Storage (GCS) | **Free** — 5 GB standard storage | Remote state backend |
| Container registry | Artifact Registry | **Free** — 500 MB storage | Docker images for Cloud Run |
| Logging | Cloud Logging | **Free** — 50 GB/month ingestion | Structured JSON logs from all components |
| Monitoring | Cloud Monitoring | **Free** for GCP metrics | Operational observability |
| CI/CD | GitHub Actions | **Free** for public repos | Not a GCP service |
| IaC | Terraform (open source) | **Free** | Manages all GCP resources declaratively |

---

## 4. Data Pipeline & Transformation Logic

The pipeline takes three data sources with incompatible formats, different update cadences, and different analytical perspectives, and fuses them into a single normalized, enriched relational model.

### 4.1 Ingestion Strategy

Each data source has a different update pattern, and the ingestion strategy for each reflects that.

**NVD (incremental pull).** The NVD REST API 2.0 supports date-range queries via `lastModStartDate` and `lastModEndDate` parameters. On each pipeline run, the ingest queries for CVEs modified since the last successful run timestamp (stored in `ingest_logs`). This means the pipeline only pulls the delta — not the full 250,000+ CVE catalog — on each execution. NVD responses are paginated (`startIndex`, `resultsPerPage`), so the ingest handles multi-page fetches.

The **initial backfill** is a special case: it walks the full 250,000+ record history through pagination, and NVD's unauthenticated rate limit makes that a long-running operation. It is run **once, out-of-band** — from the operator's machine (or the VM) as a provisioning bootstrap step, not through the scheduled `cvestream-pipeline` Cloud Run service, whose 900s timeout it would exceed (`02-infrastructure-plan.md` section 1.2 and section 6 step 10). Every subsequent run is an incremental delta sized comfortably within that timeout.

**KEV (full catalog refresh).** The KEV catalog is small — roughly 1,200 entries as of mid-2025. It's a single JSON file. There's no incremental API and no need for one at this scale. Each pipeline run downloads the entire catalog and upserts all records. The simplicity here is a feature: there's no state to track, no pagination to manage, and no risk of missing a removed entry.

**EPSS (daily CSV download).** EPSS publishes a single CSV file daily containing scores for every CVE in their model. Like KEV, the full file is downloaded on each run. The CSV is parsed, and scores are matched to existing CVE records by CVE ID. EPSS files are date-stamped, so the pipeline can verify it's processing the latest available data.

The pipeline scheduling via Cloud Scheduler aligns with the slowest meaningful update cadence — daily — which captures NVD incremental changes, the latest KEV catalog state, and the fresh EPSS scores in a single coordinated run.

### 4.2 Normalization

Raw NVD JSON is deeply nested. A single CVE response object contains the CVE metadata, one or more CVSS scoring objects (potentially across CVSS versions 2.0, 3.0, 3.1, and 4.0), and a list of CPE match criteria defining affected products. The normalization step decomposes this into the relational structure defined in section 5.

**CVE metadata → `cves` table.** The top-level CVE fields — `cve_id`, description (extracted from the English-language description array), `published_date`, `modified_date`, and source identifier — are extracted and mapped to the `cves` table.

**CVSS scoring → `cvss_scores` table.** A single CVE can have CVSS scores across multiple versions (a CVE published in 2018 might have both a v3.1 and a v2.0 score; a recent CVE might have v3.1 and v4.0). Each scoring object is extracted as a separate row keyed on `(cve_id, cvss_version)`. The vector string is stored intact for reference, and individual vector components (`attack_vector`, `attack_complexity`, etc.) are parsed out of the vector string into discrete columns for direct querying.

**CPE match criteria → `affected_products` table.** NVD represents affected products as CPE 2.3 match strings — structured identifiers like `cpe:2.3:a:apache:log4j:2.14.1:*:*:*:*:*:*:*` — embedded in a nested configuration tree with AND/OR logic. The pipeline parses these CPE strings to extract `vendor`, `product`, and version range boundaries (`versionStartIncluding`, `versionEndExcluding`, etc.). Each CPE match becomes a row in `affected_products`, flattening the nested structure into a queryable form. This decomposition is what makes queries like "show me all critical CVEs affecting Apache products" possible without parsing CPE strings at query time.

### 4.3 Enrichment Join

After normalization, the pipeline joins enrichment data from KEV and EPSS onto the base CVE records. The join key is always `cve_id` — all three sources use the standard CVE identifier format (`CVE-YYYY-NNNNN`).

The challenge isn't the join logic itself (it's a straightforward left join on CVE ID) — it's that the three sources have different shapes and different update frequencies:

- NVD provides the base CVE records (JSON, continuous updates).
- KEV provides a boolean signal — is this CVE in the catalog? — plus date metadata (JSON, irregular updates). Most CVEs won't have a KEV match.
- EPSS provides a probability score and percentile (CSV, daily). Coverage is broad but not universal — some CVEs are too new or too niche for EPSS to score.

The enrichment logic writes to the `enrichments` table: `kev_status` (boolean), `kev_date_added`, `kev_due_date`, `epss_score`, `epss_percentile`, and the computed `composite_risk_score`. For CVEs without KEV or EPSS matches, the corresponding fields are null — the absence of enrichment data is itself informative (an unscored CVE is lower priority than one with data in all three dimensions).

### 4.4 Composite Risk Score Computation

The composite risk score synthesizes three independent risk dimensions into a single prioritization metric:

- **CVSS base score (0–10):** How severe is the vulnerability's technical impact? Static — doesn't change over time.
- **EPSS probability (0–1):** How likely is this vulnerability to be exploited in the next 30 days? Predictive, updates daily.
- **KEV status (boolean):** Is this vulnerability confirmed to be actively exploited in the wild? The strongest signal — confirmed active exploitation.

The principle: a CVE that scores high across all three dimensions — severe impact, high exploitation probability, and confirmed active exploitation — is categorically more urgent than one that scores high on only one axis. A CVSS 9.8 with no exploitation evidence is a theoretical risk. A CVSS 7.5 that's in the KEV catalog with an EPSS score of 0.90 is an active threat.

The exact weighting formula will be determined during implementation. The inputs are fixed; the relative weights are a tuning decision. Possible approaches range from a simple weighted product to a tiered model where KEV status acts as a multiplier.

The composite score is computed during the enrichment phase and stored in `enrichments.composite_risk_score`. It's recomputed on each pipeline run because EPSS scores update daily — a CVE's risk profile is not static.

### 4.5 Idempotency and Upsert Behavior

The pipeline is safe to re-run without duplicating data. Every write operation uses insert-or-update (upsert) semantics keyed on the natural identifier:

- `cves`: upsert on `cve_id`
- `cvss_scores`: upsert on `(cve_id, cvss_version)`
- `affected_products`: delete-and-reinsert per CVE — the full CPE configuration is replaced on each update, and the table uses a surrogate `id` PK (section 5.3) rather than a natural-key constraint, so there is no `ON CONFLICT` target to upsert against
- `enrichments`: upsert on `cve_id`
- `ingest_logs`: insert-only (append), composite key `(run_id, source)` — one `run_id` per pipeline execution, one row per source under it

A failed run can be safely retried. A full re-backfill can be run without creating duplicates. Primary key constraints and `ON CONFLICT` clauses in PostgreSQL enforce this at the database level rather than in application logic.

Each pipeline run writes to `ingest_logs` with run status, record counts, timing, and any error messages — providing operational visibility into pipeline health and a clear audit trail for debugging.

---

## 5. Data Model

The PostgreSQL schema is normalized into five tables. The normalization reflects the structure of the source data: a CVE can have multiple CVSS scores (across versions), multiple affected products, and zero or one enrichment record.

### 5.1 `cves` — Core CVE Records

| Column | Type | Constraints | Notes |
|---|---|---|---|
| `cve_id` | `VARCHAR(20)` | **PK** | e.g., `CVE-2024-12345` |
| `description` | `TEXT` | `NOT NULL` | English-language description |
| `published_date` | `TIMESTAMPTZ` | `NOT NULL` | NVD publication timestamp |
| `modified_date` | `TIMESTAMPTZ` | `NOT NULL` | Last modification in NVD |
| `source` | `VARCHAR(100)` | | Reporting organization |
| `created_at` | `TIMESTAMPTZ` | `DEFAULT NOW()` | Pipeline insert time |
| `updated_at` | `TIMESTAMPTZ` | `DEFAULT NOW()` | Pipeline last-update time |

This is the anchor table. Every other table references `cve_id` as a foreign key.

### 5.2 `cvss_scores` — Severity Scoring

| Column | Type | Constraints | Notes |
|---|---|---|---|
| `cve_id` | `VARCHAR(20)` | **FK → cves**, composite PK | |
| `cvss_version` | `VARCHAR(5)` | Composite PK | `"2.0"`, `"3.1"`, `"4.0"` |
| `base_score` | `NUMERIC(3,1)` | `NOT NULL` | 0.0–10.0 |
| `severity` | `VARCHAR(10)` | `NOT NULL` | `NONE`, `LOW`, `MEDIUM`, `HIGH`, `CRITICAL` |
| `vector_string` | `VARCHAR(200)` | | Full CVSS vector |
| `attack_vector` | `VARCHAR(20)` | | `NETWORK`, `ADJACENT`, `LOCAL`, `PHYSICAL` |
| `attack_complexity` | `VARCHAR(10)` | | `LOW`, `HIGH` |

Separate from `cves` because a single CVE can have scores across multiple CVSS versions. The composite primary key `(cve_id, cvss_version)` enforces one score per version per CVE.

### 5.3 `affected_products` — Normalized CPE Data

| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | `SERIAL` | **PK** | Surrogate key |
| `cve_id` | `VARCHAR(20)` | **FK → cves**, indexed | |
| `vendor` | `VARCHAR(200)` | `NOT NULL` | e.g., `"apache"` |
| `product` | `VARCHAR(200)` | `NOT NULL` | e.g., `"log4j"` |
| `version_start` | `VARCHAR(50)` | | Lower version bound |
| `version_end` | `VARCHAR(50)` | | Upper version bound |
| `version_start_type` | `VARCHAR(10)` | | `"including"` or `"excluding"` |
| `version_end_type` | `VARCHAR(10)` | | `"including"` or `"excluding"` |

This table is the result of flattening nested CPE match criteria (see section 4.2). A single CVE affecting three Apache products across two version ranges produces six rows. The vendor/product columns are indexed to support the API's vendor and product filter queries.

### 5.4 `enrichments` — Joined Enrichment Data

| Column | Type | Constraints | Notes |
|---|---|---|---|
| `cve_id` | `VARCHAR(20)` | **PK, FK → cves** | One enrichment record per CVE |
| `kev_status` | `BOOLEAN` | `DEFAULT FALSE` | In CISA KEV catalog? |
| `kev_date_added` | `DATE` | | When CISA added it |
| `kev_due_date` | `DATE` | | CISA remediation deadline |
| `epss_score` | `NUMERIC(6,5)` | | Exploitation probability (0–1) |
| `epss_percentile` | `NUMERIC(6,5)` | | Percentile ranking (0–1) |
| `composite_risk_score` | `NUMERIC(5,2)` | | Computed from CVSS + EPSS + KEV |
| `last_enriched_at` | `TIMESTAMPTZ` | `DEFAULT NOW()` | Timestamp of last enrichment run |

One-to-one with `cves`. The `composite_risk_score` is recomputed on each pipeline run because EPSS scores change daily. Null EPSS or KEV fields mean the CVE wasn't matched in that source.

### 5.5 `ingest_logs` — Pipeline Operational Metadata

| Column | Type | Constraints | Notes |
|---|---|---|---|
| `run_id` | `UUID` | **Composite PK** | One per pipeline execution (shared across that run's source rows) |
| `source` | `VARCHAR(20)` | **Composite PK** | `"nvd"`, `"kev"`, `"epss"` |
| `status` | `VARCHAR(10)` | `NOT NULL` | `"success"`, `"failure"`, `"partial"` |
| `records_processed` | `INTEGER` | | Total records seen |
| `records_inserted` | `INTEGER` | | New records created |
| `records_updated` | `INTEGER` | | Existing records updated |
| `started_at` | `TIMESTAMPTZ` | `NOT NULL` | Run start time |
| `completed_at` | `TIMESTAMPTZ` | | Run end time |
| `error_message` | `TEXT` | | Error details on failure |

This table is append-only — no upserts. Each pipeline run generates one `run_id` and writes one row per source ingested (typically three: `nvd`, `kev`, `epss`), so the primary key is the composite `(run_id, source)` — a single `run_id` is **not** unique on its own. It's the operational backbone for monitoring pipeline health, debugging failures, and tracking data freshness.

---

## 6. API Design

There is no frontend. The API is the product. FastAPI's built-in Swagger UI at `/docs` provides an interactive interface for exploring endpoints, inspecting response schemas, and executing queries.

### 6.1 Endpoints

**Core CRUD**

`GET /cves` — Paginated list of CVEs with filtering.

| Parameter | Type | Description |
|---|---|---|
| `severity` | `string` | Filter by CVSS severity: `NONE`, `LOW`, `MEDIUM`, `HIGH`, `CRITICAL` |
| `vendor` | `string` | Filter by affected vendor (e.g., `apache`) |
| `product` | `string` | Filter by affected product (e.g., `log4j`) |
| `date_from` | `date` | Published after this date |
| `date_to` | `date` | Published before this date |
| `kev_only` | `boolean` | Only CVEs in the KEV catalog |
| `page` | `integer` | Page number (default: 1) |
| `page_size` | `integer` | Results per page (default: 20, max: 100) |

Returns a paginated list of CVE summaries with severity and enrichment status.

`GET /cves/{cve_id}` — Full CVE detail.

Returns the complete record for a single CVE: core metadata, all CVSS scores across versions, all affected products, and full enrichment data (KEV status, EPSS score, composite risk score).

**Analytical**

`GET /cves/trending` — Recently published high-risk CVEs ranked by composite risk score. Filters to recent CVEs (configurable window, default 7 days), joins across the enrichment data, and returns results ordered by composite risk score descending.

`GET /cves/stats` — Aggregate analytics. Returns CVE counts by severity, most-affected vendors, KEV addition rate over time, and EPSS score distribution.

**Operational**

`GET /health` — Health check. Returns service status, database connectivity, and the last successful pipeline run timestamp — `MAX(completed_at)` over `ingest_logs` rows where `status = 'success'` (across all sources, since `ingest_logs` is keyed on `(run_id, source)`).

---

## 7. Tech Stack & Justifications

| Layer | Technology | Rationale |
|---|---|---|
| Cloud platform | GCP (free tier) | Compute Engine's Always Free e2-micro provides a persistent VM at $0/month — the only major cloud with a free tier suitable for a self-hosted database. |
| IaC | Terraform | Provider-agnostic, declarative, industry standard. CloudFormation is AWS-locked; Pulumi has weaker adoption. |
| Database | PostgreSQL (self-hosted on Compute Engine) | Cloud SQL has no permanent free tier (~$7–10/month after trial). Self-hosting on e2-micro eliminates that cost while keeping full control over installation, configuration, and backup strategy. Firestore would be a poor fit for the relational join model this pipeline requires. |
| API framework | FastAPI (Python) | Auto-generated OpenAPI/Swagger docs at `/docs`. Type validation via Pydantic catches bad inputs at the boundary. Async support. Flask doesn't generate docs; Django is overkill for a pure API. |
| API hosting | Cloud Run | Free tier (2M requests/month, 180K vCPU-sec). Serverless container runtime — deploy a Docker image, Cloud Run handles the rest. |
| Containerization | Docker | Required for Cloud Run deployment. Also enables consistent local development via `docker-compose.yml`. |
| CI/CD | GitHub Actions | More widely adopted than Cloud Build and not GCP-locked. Generous free tier for public repos. |
| Testing | pytest | Python standard. Runs in CI with coverage reporting. |
| Secret management | GCP Secret Manager | Credentials stored outside the application and outside environment variables. Free tier (6 active versions, 10K access ops) is more than sufficient. |
| Terraform state | GCS remote backend | Remote state with locking is a hard requirement for any non-trivial Terraform deployment. Local state files have no locking and no recovery path. GCS is free within 5 GB. |
| Logging | Structured JSON → Cloud Logging | Structured logs are queryable by field (`cve_id`, `pipeline_stage`, `error_type`), not just grep-able text. Cloud Logging ingestion is free up to 50 GB/month. |
| Monitoring | Cloud Monitoring | Free for GCP-native metrics. Surfaces pipeline run health and API error rates without additional instrumentation. |
| Scripting | Bash | VM setup, Postgres installation and configuration, backup scripts — the operational glue between Terraform provisioning and a running system. |

---

## 8. Cost Analysis

### 8.1 Persistent Production Costs: $0/month

The production environment runs entirely within GCP's Always Free tier:

- **Compute Engine e2-micro:** 1 free instance per billing account in US regions. Runs PostgreSQL 24/7.
- **Standard persistent disk:** 30 GB free, included with the e2-micro. CVE data volume is well under this.
- **Cloud Run:** 2M requests/month and 180K vCPU-seconds free.
- **Cloud Scheduler:** 3 free jobs. The pipeline needs 1.
- **Secret Manager:** 6 active secret versions, 10K access operations/month free.
- **Cloud Storage:** 5 GB free. Terraform state files are measured in kilobytes.
- **Artifact Registry:** 500 MB free. A single Docker image.
- **Cloud Logging:** 50 GB/month free ingestion.
- **Cloud Monitoring:** Free for GCP-native metrics.

No service in the stack exceeds its free tier boundary at this project's scale.

### 8.2 Ephemeral Development Environment Costs

The ephemeral dev environment (see `02-infrastructure-plan.md`) spins up a temporary e2-micro during CI runs for integration testing. At ~$0.0076/hour for e2-micro compute, a 10-minute CI run costs roughly $0.001. Even with 100 CI runs per month, that's $0.10/month.

### 8.3 Why Not Cloud SQL

GCP's managed PostgreSQL service (Cloud SQL) has no permanent free tier. The smallest instance costs ~$7–10/month after the 90-day trial expires. Self-hosting PostgreSQL on the free e2-micro eliminates that cost permanently, and requires managing the database installation, configuration, and backup process directly — work that Cloud SQL would otherwise abstract away.

### 8.4 Region Constraint

The free tier e2-micro is only available in three US regions: `us-west1` (Oregon), `us-central1` (Iowa), and `us-east1` (South Carolina). All GCP resources must be deployed to one of these regions. Deploying to any other region incurs compute charges immediately.
