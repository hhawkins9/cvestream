# cvestream — Executive Summary

> A one-page orientation to the project. For depth on any point, see the
> referenced doc. Reading order for detail: `01-project-overview.md` →
> `02-infrastructure-plan.md` → `03-cicd-plan.md` → `04-implementation-roadmap.md`,
> with `decisions-and-hygiene.md` and `05-runbook-plan.md` as support.

## What it is

cvestream is a vulnerability-intelligence API. It ingests three public security
data sources, normalizes them into one relational model, computes a composite
risk score, and serves the result through a REST API. There is no frontend — the
API (with FastAPI's Swagger UI at `/docs`) is the product. The whole thing runs on
**GCP's Always Free tier at $0/month**, managed with Terraform and deployed via
GitHub Actions.

The design prioritizes infrastructure and data-engineering depth over operational
simplicity — self-hosted DB over managed, manual steps before automation, deferred
machinery — because each of those choices requires more deliberate engineering than
the easier alternative.

## The core idea

Three sources each answer a different question about a vulnerability:

- **NVD** (primary) — *how severe is it?* CVSS scores, descriptions, affected
  products. The base record every CVE flows through.
- **CISA KEV** (enrichment) — *is it being exploited right now?* A confirmed-exploitation catalog (~1,200 entries).
- **EPSS** (enrichment) — *how likely is exploitation in the next 30 days?* A daily probability score (0–1).

Joining all three on `cve_id` and folding them into a **composite risk score** is
the project's value proposition: it surfaces what actually warrants attention,
not just what scores highest on one axis. (A CVSS 9.8 nobody exploits is lower
priority than a CVSS 7.5 in the KEV catalog with a 0.90 EPSS score.) The exact
weighting formula is pinned down during implementation.

## How it works

A **Python pipeline** fetches → normalizes → enriches → scores, writing to a
**5-table PostgreSQL schema** (`cves`, `cvss_scores`, `affected_products`,
`enrichments`, `ingest_logs`). All writes are idempotent (upserts on natural
keys), so re-runs never duplicate data. NVD is pulled incrementally (delta since
last run); KEV and EPSS are small enough to refresh in full each run. A daily
**Cloud Scheduler** job (06:00 UTC, after EPSS publishes) triggers the pipeline.

The API exposes six endpoints: `GET /cves` (filtered + paginated),
`/cves/{id}` (full detail), `/cves/trending` (risk-ranked recent), `/cves/stats`
(aggregates), and `/health`.

## Architecture (all GCP free tier)

| Concern | Service | Notes |
|---|---|---|
| Database | Compute Engine **e2-micro** | Self-hosted Postgres 15, always-on |
| API | Cloud Run (`cvestream-api`) | Public, scales to zero |
| Pipeline | Cloud Run (`cvestream-pipeline`) | Separate service; auth-required, scheduler-triggered |
| Scheduling | Cloud Scheduler | 1 daily job |
| Secrets | Secret Manager | DB password + connection string |
| State / images / logs | GCS, Artifact Registry, Cloud Logging | Terraform state, Docker images, structured JSON logs |
| CI/CD | GitHub Actions | Workload Identity Federation — no SA keys |

Region is locked to a US free-tier zone (`us-east1`). API and pipeline are
deliberately **separate Cloud Run services** (different resource profiles,
timeouts, triggers, ingress).

## Key decisions & their reasons

- **Self-hosted Postgres on e2-micro**, not Cloud SQL — Cloud SQL has no permanent
  free tier (~$7–10/mo). Cost is the driver; it also signals infra depth.
- **Postgres exposed on 5432 to `0.0.0.0/0`**, secured by `scram-sha-256` + a strong
  generated password. The clean answer (VPC connector) costs ~$7/mo and breaks the
  free-tier constraint. This is the project's main accepted security trade-off.
- **Ephemeral dev environment** — CI spins up a full GCP stack per feature branch,
  runs integration tests against real infra, then tears it down (`if: always()`).
  Forced by the one-free-e2-micro-per-account limit; also a more sophisticated
  pattern than two static environments.
- **Manual-before-automated, everywhere** — the NVD backfill, prod schema
  migration, and first deploys are all done by hand before CI automates them. The
  governing principle: *defer machinery until there's a caller for it.*

## Build order (6 phases)

The Tier-1 go/no-go checks passed before Phase 0 — free-tier eligibility, the
single-e2-micro quota, and spikes confirming NVD throughput and data-source
shapes. The phases:

0. **Scaffolding** — LICENSE, `.gitignore`, README stub, repo tree, docker-compose.
1. **Data model + pipeline** — local, against docker-compose Postgres.
2. **API** — local, FastAPI on the populated DB.
3. **Terraform + manual prod bring-up** — first GCP contact, by hand.
4. **Containerize + manual deploy** — real images on Cloud Run; the system goes
   live; the substantive README is written here.
5. **CI/CD automation** — GitHub Actions wraps the now-proven manual steps.

The ordering is intentionally *not* "infra → app → deploy." The app is built and
proven locally first, prod is brought up by hand, and CI comes last — so a red
build is always the pipeline's fault, never an untrusted app's.

## What's deliberately out of scope

Automated prod migrations, per-SHA dev isolation, alerting/dashboards, automated
rollback, and connection pooling are all **deferred** — each is machinery with no
current caller. A planned **operational runbook** (`05-runbook-plan.md`) documents
failure modes and recovery; it's written in two passes from real operational
experience, not upfront fiction.

## Cost

**$0/month** in steady state — every service stays within Always Free limits.
Ephemeral CI dev environments cost ~$0.001 per run (cents per month). The single
hard constraint: only **one free e2-micro per billing account**, so a stray second
VM (e.g. a leftover CI environment) both incurs charges and can block the prod quota.
