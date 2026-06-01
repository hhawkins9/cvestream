# Implementation Roadmap

> This document defines the phased build order for cvestream, the definition of done for each phase, and the dependencies between phases. It is the sequencing layer on top of the other three docs: architecture and data model in `01-project-overview.md`, GCP resources and Terraform in `02-infrastructure-plan.md`, CI/CD and the ephemeral environment in `03-cicd-plan.md`. Where a phase implements something specified elsewhere, this doc points to the section rather than restating it.

---

## 1. Sequencing Principle

The build order follows one rule: **nothing automated gets built before the manual version of it has been proven by hand.**

This is the same instinct that runs through the rest of the project — defer machinery until there's a caller for it (`03-cicd-plan.md` section 10.3 on prod migrations, section 4.5 on per-SHA dev namespacing). Applied to build order, it means the application is built and tested locally before any cloud infrastructure exists; prod is provisioned and deployed by hand before CI automates it; and the ephemeral dev environment — the most operationally complex piece — comes last, because it's the thing that wraps an already-working system, not the thing you debug a system inside of.

The consequence is that the dependency chain is *not* the textbook "infra → app → deploy" arc. Infrastructure is built late, because the app doesn't need cloud Postgres to be developed against — `docker-compose` Postgres (`02-infrastructure-plan.md` section 4.3) is byte-compatible enough that the entire data pipeline and API can be written, tested, and iterated locally. Standing up GCP first would mean burning CI cycles and provisioning time debugging application logic that has nothing to do with the cloud.

The same instinct sorts the *project artifacts* (LICENSE, `.gitignore`, README, architecture diagram, Makefile). Scaffolding with no dependencies — `LICENSE`, `.gitignore` — leads, because `.gitignore` must be correct before the first commit. Artifacts that *describe what exists* — the substantive README, the architecture diagram, the bulk of the Makefile — trail the work, written once the thing they document is real rather than imagined.

Each phase below is independently verifiable. You can stop at the end of any phase and have something that works and proves something, rather than a half-wired system that only makes sense once the next phase lands.

**Preconditions.** The Tier-1 go/no-go checks were completed before Phase 0: GCP free-tier eligibility and the single-e2-micro quota were confirmed, and spikes verified NVD throughput (a daily delta fits the pipeline's 900s timeout; no NVD API key needed) and the real response shapes of all three data sources. The remaining connectivity and tooling checks are folded into the per-phase validation gates (§6.0 before Phase 3, §8.0 before Phase 5) rather than a standalone gate.

---

## 2. Phase Overview

```
Phase 0: Repo scaffolding                 (LICENSE, .gitignore, README stub, Makefile)
        │
        ▼
Phase 1: Data model + pipeline core       (local, docker-compose)
        │
        ▼
Phase 2: API                              (local, docker-compose)
        │
        ▼
Phase 3: Terraform + manual prod bring-up (GCP, by hand)
        │
        ▼
Phase 4: Containerize + manual deploy      (GCP, by hand)
        │
        ▼
Phase 5: CI/CD automation                  (GitHub Actions + ephemeral dev)
```

Phase 0 is pure repo hygiene with no dependency on anything later. Phases 1 and 2 have no GCP dependency at all. Phase 3 is the first time anything touches GCP, and it's done manually following the provisioning sequence in `02-infrastructure-plan.md` section 6. Phase 4 gets real images onto Cloud Run by hand — and, now that the system runs, is where the substantive README and the architecture diagram get written. Phase 5 automates what phases 3 and 4 established and finalizes the README with CI/coverage badges.

The hard ordering constraints between phases:

- Phase 0 has no prerequisites and technically blocks nothing, but it goes first because `.gitignore` must exist before the first commit — anything committed lives in git history forever (`decisions-and-hygiene.md` section 3.2).
- Phase 2 needs the data model and a populated local database from Phase 1 to return real responses.
- Phase 3 needs the Alembic `001_initial_schema` migration from Phase 1 — the provisioning sequence applies it as step 7.
- Phase 4 needs both application images, which means Phase 1 (pipeline) and Phase 2 (API) are both done.
- Phase 5's integration tests need the same migration path, the same images, and the same deploy mechanics that phases 3 and 4 prove manually.

---

## 3. Phase 0 — Repo Scaffolding

The hygiene files that must exist before the first commit. This phase leads the work precisely because it has no dependency on anything built later — and because `.gitignore` must be right *before* the first commit, since anything committed lives in history forever (`decisions-and-hygiene.md` section 3.2).

### 3.1 Scope

- `LICENSE` — pick an open-source license. `decisions-and-hygiene.md` section 3.3 lists it as an expected artifact whose absence reads as unprofessional. Zero dependencies; do it day one.
- `.gitignore` — the full ignore set from `decisions-and-hygiene.md` section 3.2 (secrets and credentials, `*.tfstate` and `.terraform/`, Python and Docker artifacts, IDE files, AI context files). Established before the first commit, never retrofitted.
- `README.md` **stub** — project name, the one-line elevator pitch, and a "work in progress" note. The substantive README is deliberately deferred to Phase 4 (see section 7), because run instructions and screenshots can only be honest once the system runs.
- `Makefile` **skeleton** — created with little more than a `help` target. It grows one phase at a time as each phase encodes the commands it has just proven by hand. No speculative targets for commands that don't exist yet.
- Repository skeleton — the directory tree from `decisions-and-hygiene.md` section 1 (`src/`, `terraform/`, `scripts/`, `tests/`, `.github/workflows/`, `docs/`), plus `docker-compose.yml` for the local Postgres the next two phases develop against (`02-infrastructure-plan.md` section 4.3).

### 3.2 Definition of Done

- The first commit contains `LICENSE`, `.gitignore`, a `README.md` stub, an initial `Makefile`, the directory skeleton, and `docker-compose.yml`.
- `.gitignore` is verified to exclude every secret/credential/state pattern *before* anything else is committed.
- `docker-compose up` brings up a local Postgres instance that Phase 1 can target.

### 3.3 Notes

`LICENSE` and `.gitignore` *lead* the project; the README, the architecture diagram, and the bulk of the Makefile *trail* it. That split is the same instinct as the rest of the roadmap: scaffolding with no dependencies goes first, while artifacts that describe what exists are written once the thing they describe is real.

---

## 4. Phase 1 — Data Model and Pipeline Core

Everything in this phase runs against local `docker-compose` Postgres. No GCP.

### 4.1 Scope

- SQLAlchemy models in `src/models/` for the five tables in `01-project-overview.md` section 5: `cves`, `cvss_scores`, `affected_products`, `enrichments`, `ingest_logs`.
- Alembic setup in `src/migrations/` (`03-cicd-plan.md` section 10.2) and the `001_initial_schema` migration that creates all five tables. This migration is a Phase 1 deliverable, not a Phase 3 one — Phase 3 only *applies* it.
- The three ingest paths (`01-project-overview.md` section 4.1): NVD incremental pull with pagination, KEV full-catalog refresh, EPSS daily CSV download.
- Normalization (section 4.2): NVD JSON → relational decomposition, CVSS vector parsing, CPE 2.3 string flattening.
- Enrichment join (section 4.3) and composite risk score computation (section 4.4). The weighting formula gets pinned down here — the inputs are fixed, the relative weights are the open tuning decision called out in the overview.
- Upsert/idempotency semantics (section 4.5): `ON CONFLICT` upserts on the natural identifiers for `cves`, `cvss_scores`, and `enrichments`; delete-and-reinsert per CVE for `affected_products` (surrogate PK, no natural-key conflict target); append-only `ingest_logs` keyed on `(run_id, source)`.
- The NVD initial backfill path *and* the incremental delta path. These are different enough to call out: the backfill walks the full 250,000+ record catalog through pagination and is the run most likely to hit NVD rate limits; the incremental path keys off the last successful run timestamp in `ingest_logs`. Both must work before the pipeline is "done," because the very first prod run is a backfill (run out-of-band — see section 7) and every subsequent run is a delta.
- `Makefile`: add the targets this phase introduces — `make test` (unit suite), `make pipeline-run` (run the pipeline against local Postgres), and `docker-compose up`/`down` wrappers.

### 4.2 Definition of Done

- The pipeline runs end-to-end against local Postgres: fetch from all three sources, normalize, enrich, compute scores, write to all five tables, log the run to `ingest_logs`.
- Running the pipeline twice produces no duplicate rows (idempotency verified).
- Unit tests (`03-cicd-plan.md` section 5.1) pass: transformation logic, composite score computation against known inputs, CPE/CVSS parsing, input validation, migration logic. Under 30 seconds, no GCP, no network.
- A scoped integration-style run (narrow NVD time window, the same shape the CI integration test will use per `03-cicd-plan.md` section 5.2) completes against local infra in under two minutes.

### 4.3 Notes

The backfill is the riskiest single operation in the project and it's worth shaking out here, locally, where a failed run costs nothing. NVD pagination edge cases (partial pages, rate-limit backoff, resumability) are far cheaper to debug against `docker-compose` than against an ephemeral CI environment with a five-minute teardown clock running.

---

## 5. Phase 2 — API

Still local. FastAPI on top of the Phase 1 model and a locally-populated database.

### 5.1 Scope

The six endpoints in `01-project-overview.md` section 6.1:

- `GET /cves` — pagination and the full filter set (severity, vendor, product, date range, KEV-only).
- `GET /cves/{cve_id}` — full detail join across `cves`, `cvss_scores`, `affected_products`, `enrichments`.
- `GET /cves/trending` — composite-risk-ranked recent CVEs. Real analytical query, not a passthrough.
- `GET /cves/stats` — aggregate analytics.
- `GET /health` — status, DB connectivity, last successful pipeline run timestamp from `ingest_logs`. This endpoint's contract matters because the smoke tests (`03-cicd-plan.md` section 5.3) depend on its exact shape, including the null-`last_pipeline_run`-on-first-deploy behavior.

Pydantic response models for all of the above (the schema-validation surface the unit tests cover).

- `Makefile`: add `make api` (run FastAPI locally) and `make migrate` (apply Alembic against local Postgres).

### 5.2 Definition of Done

- All six endpoints return correct, schema-valid responses against a locally-populated database.
- Pagination and every filter behave correctly (these are integration-test targets in `03-cicd-plan.md` section 5.2, but the behavior is built and unit-tested here against `TestClient` with mocked DB calls).
- `/docs` Swagger UI renders and is usable — it's the product's interface (`01-project-overview.md` section 6).
- `/health` returns the exact contract the smoke tests will assert against, including first-deploy edge cases.

---

## 6. Phase 3 — Terraform and Manual Prod Bring-Up

First contact with GCP. This phase *is* the provisioning sequence in `02-infrastructure-plan.md` section 6, run by hand, once. The Terraform modules get written here; the rest is executing that sequence in order.

### 6.0 Pre-phase validation

Run these checks before writing any Terraform. Each one is a go/no-go for the approach it validates; a failure changes the plan, not just the code.

- **Cloud Run → VM TCP 5432 over public IP.** Prove a Cloud Run container can open a TCP 5432 connection to a VM's external IP through the `allow-postgres-cloudrun` firewall rule (`02-infrastructure-plan.md` section 3.2). Spike: deploy a trivial Cloud Run service that connects to a throwaway Postgres-on-e2-micro and runs `SELECT 1`. Pass: connection succeeds. Fails → the networking approach in `02-infrastructure-plan.md` section 3 changes (and the free-tier story with it).
- **Scheduler → Cloud Run auth.** Confirm a Cloud Scheduler job with an OIDC token + `roles/run.invoker` can invoke a Cloud Run service set to `ingress=all` + authentication required. Pass: scheduler fires, service returns 200; an unauthenticated public request returns 403. Fails → revisit the ingress/auth decision in `02-infrastructure-plan.md` section 1.2.
- **postgresql-15 apt installable.** Confirm `postgresql-15` and `google-cloud-cli` install cleanly via apt on Ubuntu 22.04 LTS — the OS and package versions the startup script assumes (`02-infrastructure-plan.md` section 3.4). Fails → update the startup script's package names/versions before writing `setup-postgres.sh`.
- **terraform init against GCS backend.** Confirm the `google` Terraform provider version is pinned and `terraform init` succeeds against the GCS state bucket. Fails → resolve before any `terraform apply`.
- **Alembic over network.** Confirm an Alembic migration run from the operator's laptop can reach a remote Postgres instance via external IP — the pattern used in provisioning step 7 (`02-infrastructure-plan.md` section 6). Fails → surface before applying `001_initial_schema` to prod.

### 6.1 Scope

- The six Terraform modules in `02-infrastructure-plan.md` section 2.1: `compute`, `cloud_run`, `scheduler`, `secrets`, `artifact_registry`, `iam`, wired by the root `main.tf`.
- The GCS state bucket (section 1.4) — created manually first; chicken-and-egg, Terraform can't create its own backend.
- `backend.tf`, `variables.tf`, `outputs.tf`, the `prod.tfvars` / `dev.tfvars` files, and the committed `terraform.tfvars.example` template (section 2.2; `decisions-and-hygiene.md` section 3.3). Both tfvars sets are written now even though dev isn't exercised until Phase 5 — the modules are environment-parameterized from the start, so dev values are just the other half of a config that already has to exist.
- `scripts/setup-postgres.sh` (section 3.4) — the idempotent VM startup script.
- Execution of provisioning steps 1–7: bucket → enable APIs → secrets-module apply → set secret values → full apply → verify VM → apply `001_initial_schema` by hand from the operator's laptop against the prod VM's external IP.
- `Makefile`: add `make tf-plan` / `make tf-apply` / `make tf-destroy` wrapping the explicit `-var-file` commands (so the right environment is always named explicitly).

### 6.2 Definition of Done

- `terraform apply -var-file=environments/prod.tfvars` brings up the full prod stack cleanly.
- Postgres is running on the VM, reachable, with the `cvestream` user and `cvestream` database created by the startup script.
- The `001_initial_schema` migration is applied to prod — all five tables exist. Per `03-cicd-plan.md` section 10.3, this is the *only* place the prod schema is created; there is no automated prod migration job, and there won't be until a `002_` migration justifies building one.
- Secret Manager holds `cvestream-db-password` and `cvestream-db-connection-string` with real values (the connection string set after the VM IP is known).
- IAP SSH into the VM works (`gcloud compute ssh cvestream-db --tunnel-through-iap`).

### 6.3 Notes

No Cloud Run images exist yet — the `cloud_run` module is applied, but it'll be pointing at image tags that aren't in Artifact Registry until Phase 4. That's fine; the service definitions exist, the running revisions come next. The `lifecycle { ignore_changes = [...image] }` block (`03-cicd-plan.md` section 6.2) is in place from the start so the eventual `gcloud run deploy` image updates don't fight Terraform.

---

## 7. Phase 4 — Containerize and Manual Deploy

Get real images onto Cloud Run by hand. This is the manual rehearsal of what `deploy.yml` will automate in Phase 5 — and, because the system is live and operating at the end of it, the natural moment to write the substantive README and refresh the architecture diagram.

### 7.1 Scope

- `Dockerfile` for the API and the pipeline (one repo, two build targets or two Dockerfiles — both images defined in `02-infrastructure-plan.md` section 1.5).
- Manual build and push to Artifact Registry at the `us-east1-docker.pkg.dev/<project-id>/cvestream/{api,pipeline}:<sha>` paths (section 1.5).
- Manual `gcloud run deploy` for both services (`03-cicd-plan.md` section 6.1) against the prod image tags.
- Run the **initial NVD backfill out-of-band** (provisioning step 10): the full 250,000+ record history is too large for the `cvestream-pipeline` Cloud Run service's 900s timeout and NVD's unauthenticated rate limit, so the backfill is run once from the operator's machine (or the VM) against prod Postgres — not through the scheduled service. This is the Phase 1 backfill path executing against prod. See `02-infrastructure-plan.md` section 1.2 and section 6 step 10.
- Verify the Cloud Scheduler → pipeline `/run` trigger works end-to-end (provisioning step 11): a manual scheduler fire, or a direct authenticated POST, runs an *incremental delta* through Cloud Run against prod Postgres.
- `Makefile`: add `make build`, `make push`, `make deploy` for the image build/push/deploy commands proven in this phase.
- **README (full version)** — written now that the system runs in prod: elevator pitch, architecture overview, how-to-run, API usage examples backed by real Swagger/`/health` output, and the cost/free-tier story. Refresh `docs/cvestream_architecture_v3.svg` to the as-built architecture (two Cloud Run services, pipeline `ingress=all` with auth, the out-of-band backfill path) and embed it in the README.

### 7.2 Definition of Done

- Both images build, push, and deploy to their Cloud Run services — by hand, no CI.
- The prod API serves real data — the out-of-band initial backfill (Phase 1 path, run from the operator's machine against prod Postgres), plus the KEV refresh and EPSS pull, have populated all five tables.
- A scheduled (or manually triggered) *incremental* run completes through the Cloud Run pipeline service, proving the steady-state path.
- `GET /health` against the prod API URL returns healthy with a real `last_pipeline_run` timestamp after the backfill.
- `README.md` is complete and accurate against the running system, and the architecture diagram matches as-built.
- The full provisioning sequence (`02-infrastructure-plan.md` section 6, steps 1–11) is complete. cvestream is live and operating on a manual loop.

### 7.3 Notes

At the end of this phase the system is fully functional in prod without any CI. Everything from here is automation of steps you've now done by hand — which means you know exactly what the automation has to reproduce, and you have a known-good manual fallback when a workflow misbehaves. The README is honest for the same reason: it documents a system you've actually run, not one you intend to build.

---

## 8. Phase 5 — CI/CD Automation

Wrap the working system in GitHub Actions. This phase implements `03-cicd-plan.md` in full.

### 8.0 Pre-phase validation

- **Workload Identity Federation / GitHub OIDC available.** Confirm WIF and GitHub OIDC are available for this GCP account before building the `deploy.yml` workflow around them (`03-cicd-plan.md` section 3.4). Fails → the keyless auth approach in CI/CD changes; fall back to service account key (with the corresponding secret management overhead).

### 8.1 Scope

- Workload Identity Federation setup (`03-cicd-plan.md` section 3.4): pool, provider with the repo-scoped `attribute-condition`, the `cvestream-ci` service account and its impersonation binding. The three repo secrets (`WIF_PROVIDER`, `WIF_SERVICE_ACCOUNT`, `GCP_PROJECT_ID`, section 9).
- The `cvestream-ci` service account IAM roles (section 7.1), including the dev-only `secretAccessor` carve-out (section 7.2).
- `deploy.yml` — the production pipeline (section 3.3). This is the automation of phases 3 and 4: lint → unit tests → build-and-push → terraform-apply → `gcloud run deploy` → smoke tests. Build this *first* of the two workflows, because it mirrors the manual steps you just validated.
- `ci.yml` — the feature-branch pipeline (section 3.2) and the ephemeral dev environment (section 4): lint → unit tests → build-and-push → deploy-dev → wait-for-postgres → migrate → integration-tests → teardown (`if: always()`).
- The supporting scripts: `wait-for-postgres.sh` (section 4.3), the dev connection-string-to-Secret-Manager wiring (section 4.2), the integration test suite (section 5.2), and the smoke tests (section 5.3).
- Pre-commit config (section 8.4): `gitleaks`/`detect-secrets`, `ruff`, `terraform fmt -check`.
- README finishing touches: add a CI status badge and a coverage badge, now that CI produces `coverage.xml` (`03-cicd-plan.md` section 5.1) and a green pipeline exists to point at.

### 8.2 Definition of Done

- A push to a feature branch runs the full `ci.yml` pipeline: spins up the ephemeral dev environment, waits for Postgres, applies migrations, runs integration tests against real dev infra, and tears the environment down whether tests pass or fail.
- A merge to `main` runs `deploy.yml`: deploys new image revisions to prod and passes smoke tests.
- Teardown is verified to run on failure — deliberately fail an integration test and confirm `teardown-dev` still destroys the dev environment (no orphaned e2-micro, which would otherwise block the free-tier quota per section 4.4).
- WIF works with no service account key anywhere in the repo or secrets.
- The README carries a passing-CI badge and a coverage badge.

### 8.3 Notes

The ephemeral environment is built last on purpose. It's the piece `03-cicd-plan.md` section 4 calls the most operationally complex part of the pipeline, and it's far easier to get right when prod already works and the integration tests have a known-good target shape from Phase 4. Building CI around a system you don't yet trust means you can't tell whether a red build is the app or the pipeline. Building it around a proven system means a red build is the pipeline, every time.

The single-writer concurrency limitation on the dev environment (section 4.5) is accepted as-is. Per-SHA namespacing is deferred until simultaneous feature-branch pushes actually collide — consistent with the project's defer-until-there's-a-caller posture.

---

## 9. Dependencies at a Glance

| Phase | Hard prerequisite | Produces (consumed by) |
|---|---|---|
| 0 — Repo scaffolding | none | LICENSE, `.gitignore`, README stub, Makefile skeleton, repo tree, `docker-compose.yml` → all phases |
| 1 — Model + pipeline | Phase 0 skeleton | Models, `001` migration, both pipeline paths, `make test`/`make pipeline-run` → Phases 3, 4 |
| 2 — API | Phase 1 model + local data | API service + `/health` contract → Phases 4, 5 |
| 3 — TF + prod bring-up | Phase 1 `001` migration | Live prod Postgres + schema, TF modules → Phases 4, 5 |
| 4 — Containerize + deploy | Phases 1, 2 (both images), Phase 3 (live infra) | Prod images + running services, full README + as-built diagram → Phase 5 |
| 5 — CI/CD | Phases 3, 4 (manual mechanics proven) | Automated dev + prod pipelines, README badges |

---

## 10. What This Roadmap Deliberately Excludes

Consistent with the scope boundaries set in the other three docs, the following are explicitly *not* phases:

- **Automated prod schema migration.** Deferred until a `002_` migration exists (`03-cicd-plan.md` section 10.3). Phase 3 applies `001` by hand and that's the whole migration story until there's a second one.
- **Per-SHA dev environment isolation.** Deferred until concurrent CI runs collide (section 4.5).
- **Alerting and custom dashboards.** Deferred — Cloud Logging and the built-in Cloud Monitoring metrics are sufficient at this scale (`02-infrastructure-plan.md` sections 1.7, 5.2).
- **Automated rollback.** Manual image-tag rollback only (`03-cicd-plan.md` section 6.3); the failure mode is rare enough and the manual fix fast enough that automation isn't justified.
- **Connection pooling (pgBouncer).** Deferred until concurrency requirements change (`02-infrastructure-plan.md` section 7).

None of these are oversights. Each is a piece of machinery with no current caller, and building it now would be infrastructure that sits idle until a real requirement arrives to shape it.
