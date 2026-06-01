# CI/CD & Development Workflow

> This document covers the CI/CD pipeline, branching strategy, testing tiers, deployment workflow, and schema migration approach for cvestream. For infrastructure details (Cloud Run services, Terraform modules, service accounts), see `02-infrastructure-plan.md`. For architecture and data pipeline logic, see `01-project-overview.md`.

---

## 1. Branching Strategy

Two branch types. Nothing else.

**`main`** — Production. Every merge to `main` triggers a production deployment: Terraform apply, Docker image push, Cloud Run deploy, smoke tests. The commit history on `main` should be clean — squash-merged from feature branches, one logical change per commit.

**Feature branches** — All development work. A push to any non-`main` branch triggers the full CI pipeline: lint, unit tests, Docker build and push, ephemeral dev environment spin-up, integration tests, teardown.

Branch naming follows `<type>/<short-description>`:

- `feat/cve-ingest-pipeline`
- `infra/terraform-compute-engine`
- `fix/epss-score-parsing`
- `ci/add-integration-tests`
- `docs/api-endpoint-docs`

Types match the commit convention (section 8). PRs from feature branches into `main` are manual — the CI pipeline provides confidence, but a human decides when the work is ready to merge.

---

## 2. Pipeline Overview

### 2.1 Feature Branch Pipeline

Triggered on every push to a non-`main` branch.

```
Push to feature branch
        │
        ▼
  Lint & Static Analysis (ruff, terraform fmt, terraform validate)
        │
        ▼
  Unit Tests (pytest --cov, no GCP dependency)
        │
        ▼
  Build & Push Docker Images (api + pipeline, tagged with dev-<git SHA>)
        │
        ▼
  Terraform Init + Plan (dev environment)
        │
        ▼
  Terraform Apply (dev) — spin up ephemeral environment
        │
        ▼
  Wait for VM Postgres readiness (poll loop)
        │
        ▼
  Run Schema Migrations (against dev database)
        │
        ▼
  Integration Tests (against real dev infrastructure)
        │
        ▼
  Terraform Destroy (dev) — tear down ephemeral environment [ALWAYS RUNS]
```

### 2.2 Production Pipeline

Triggered on merge to `main`.

```
Merge to main
        │
        ▼
  Lint & Static Analysis (same checks as feature branch)
        │
        ▼
  Unit Tests (same suite)
        │
        ▼
  Build & Push Docker Images to Artifact Registry
        │
        ▼
  Terraform Apply (prod)
        │
        ▼
  Deploy Cloud Run Services (prod — new image revision)
        │
        ▼
  Smoke Tests (GET /health, verify response)
```

---

## 3. GitHub Actions Workflow Structure

Two workflow files, not one monolithic file. The feature branch pipeline and the production pipeline have different triggers, different jobs, and different teardown requirements. Cramming both into a single file with conditional logic is harder to read and harder to debug.

### 3.1 File Layout

```
.github/
└── workflows/
    ├── ci.yml          # Feature branch pipeline (lint → test → ephemeral env → integration)
    └── deploy.yml      # Production pipeline (lint → test → build → deploy → smoke)
```

### 3.2 `ci.yml` — Feature Branch Pipeline

**Trigger:**

```yaml
on:
  push:
    branches-ignore:
      - main
```

**Jobs and dependencies:**

```
lint ──────────────┐
                   ├──► build-and-push ──► deploy-dev ──► integration-tests ──► teardown-dev
unit-tests ────────┘
```

- `lint` and `unit-tests` run in parallel — no dependency between them.
- `build-and-push` waits for both to pass. Builds Docker images for API and pipeline, tagged with `dev-${{ github.sha }}`, and pushes them to Artifact Registry. Cloud Run pulls images from the registry at deploy time — it can't deploy from a local Docker daemon — so the push is required even on feature branches. The `dev-` prefix distinguishes these from production image tags, and Artifact Registry's cleanup policy (keep latest 3) prevents storage creep.
- `deploy-dev` runs `terraform apply` against the dev environment, deploying the ephemeral VM plus dev Cloud Run services with the freshly built images.
- `integration-tests` runs after `deploy-dev` succeeds. Tests hit the dev Cloud Run URLs and the dev Postgres instance.
- `teardown-dev` runs `terraform destroy` against the dev environment. This job uses `if: always()` — it runs whether previous jobs succeeded or failed. Orphaned dev resources cost money.

### 3.3 `deploy.yml` — Production Pipeline

**Trigger:**

```yaml
on:
  push:
    branches:
      - main
```

**Jobs and dependencies:**

```
lint ──────────────┐
                   ├──► build-and-push ──► terraform-apply ──► deploy-cloudrun ──► smoke-tests
unit-tests ────────┘
```

- `lint` and `unit-tests` run in parallel, same as the feature branch pipeline.
- `build-and-push` builds Docker images and pushes them to Artifact Registry at `us-east1-docker.pkg.dev/<project-id>/cvestream/api:<sha>` and `us-east1-docker.pkg.dev/<project-id>/cvestream/pipeline:<sha>`.
- `terraform-apply` runs `terraform apply -var-file=environments/prod.tfvars` against production. This handles any infrastructure changes merged in the PR (new firewall rules, scheduler changes, etc.).
- `deploy-cloudrun` updates the Cloud Run services to the new image revision. This is a separate step from `terraform-apply` because Terraform manages the Cloud Run *service* definition, but the image tag update on each deploy can be handled via `gcloud run deploy` for faster, more targeted deploys. See section 6 for the sequencing rationale.
- `smoke-tests` hit production `GET /health` and verify the response.

Note the asymmetry with the feature branch pipeline, which *does* run migrations against the dev database: the prod pipeline has no `migrate-db` job. The initial schema is applied to prod once by hand during provisioning, and there's no automated prod migration path until a second migration exists to justify building one. See section 10.3 for the rationale. This is deliberate, not an omission.

### 3.4 GCP Authentication — Workload Identity Federation

No service account key files. No JSON credentials in GitHub Secrets. Workload Identity Federation (WIF) lets GitHub Actions authenticate to GCP using GitHub's OIDC tokens.

**Setup (one-time, done via `gcloud` or Terraform):**

1. Create a Workload Identity Pool:
```bash
gcloud iam workload-identity-pools create "github-pool" \
  --location="global" \
  --display-name="GitHub Actions Pool"
```

2. Create a Workload Identity Provider linked to the GitHub repository:
```bash
gcloud iam workload-identity-pools providers create-oidc "github-provider" \
  --location="global" \
  --workload-identity-pool="github-pool" \
  --display-name="GitHub Provider" \
  --attribute-mapping="google.subject=assertion.sub,attribute.repository=assertion.repository" \
  --issuer-uri="https://token.actions.githubusercontent.com" \
  --attribute-condition="assertion.repository=='<github-owner>/cvestream'"
```

The `attribute-condition` restricts authentication to this specific repository. Without it, any GitHub Actions workflow could impersonate the service account.

3. Grant the CI service account the ability to be impersonated via the pool:
```bash
gcloud iam service-accounts add-iam-policy-binding \
  "cvestream-ci@<project-id>.iam.gserviceaccount.com" \
  --role="roles/iam.workloadIdentityUser" \
  --member="principalSet://iam.googleapis.com/projects/<project-number>/locations/global/workloadIdentityPools/github-pool/attribute.repository/<github-owner>/cvestream"
```

**In GitHub Actions workflows:**

```yaml
- uses: google-github-actions/auth@v2
  with:
    workload_identity_provider: "projects/<project-number>/locations/global/workloadIdentityPools/github-pool/providers/github-provider"
    service_account: "cvestream-ci@<project-id>.iam.gserviceaccount.com"
```

Two values stored as GitHub repository secrets:
- `WIF_PROVIDER` — the full workload identity provider resource name
- `WIF_SERVICE_ACCOUNT` — the CI service account email

That's it. No key rotation, no leaked credentials, no JSON files.

---

## 4. Ephemeral Dev Environment Lifecycle

This is the most operationally complex part of the CI pipeline. The ephemeral dev environment is a real GCP environment — a Compute Engine VM running Postgres, dev-namespaced Cloud Run services, the whole stack — spun up for integration testing and torn down afterward.

### 4.1 Spin-Up

The `deploy-dev` job runs:

```bash
# Initialize Terraform with dev state prefix
terraform init \
  -backend-config="prefix=terraform/state/dev" \
  -reconfigure

# Apply dev environment
terraform apply \
  -var-file=environments/dev.tfvars \
  -var="api_image=us-east1-docker.pkg.dev/<project-id>/cvestream/api:dev-${GITHUB_SHA}" \
  -var="pipeline_image=us-east1-docker.pkg.dev/<project-id>/cvestream/pipeline:dev-${GITHUB_SHA}" \
  -auto-approve
```

The `-var` overrides for image tags ensure the dev Cloud Run services deploy the exact images built in this CI run.

Dev environment resources coexist with prod in the same GCP project. Resource names are namespaced: `dev-cvestream-db` (VM), `cvestream-api-dev` (Cloud Run), `cvestream-pipeline-dev` (Cloud Run), `cvestream_dev` (database name). No collisions with prod.

### 4.2 Dev Environment Database Connectivity

The dev VM gets an ephemeral external IP on each spin-up — it's different every time. The dev Cloud Run services need a connection string pointing at this IP to reach Postgres.

The flow: after `terraform apply` creates the dev VM, the CI pipeline reads the VM's external IP from Terraform outputs, constructs the dev connection string, and writes it to a dev-namespaced Secret Manager secret (`cvestream-db-connection-string-dev`). The dev Cloud Run services are configured to read from this dev secret. Since the dev secret and the dev Cloud Run services are both created by the same `terraform apply`, the wiring is handled within the Terraform module — the `cloud_run` module takes the `secrets` module's dev secret resource as an input variable.

The firewall trade-off is the same as production (see `02-infrastructure-plan.md` section 3.2): TCP 5432 open to `0.0.0.0/0`, authentication enforced at the Postgres level. The dev VM uses the same `pg_hba.conf` configuration with `scram-sha-256` and a strong generated password. The dev password is a separate secret from prod (`cvestream-db-password-dev`), generated during the CI run and destroyed with the environment.

### 4.3 The Postgres Readiness Problem

After `terraform apply` completes, the dev VM exists and the startup script (`setup-postgres.sh`) has been triggered — but it hasn't finished yet. The script installs Postgres, creates the user and database, and configures `pg_hba.conf`. On a cold e2-micro, this takes 60–120 seconds.

Integration tests can't run until Postgres is accepting connections. The CI pipeline needs an explicit wait step.

**Implementation — poll via SSH through IAP:**

```bash
# wait-for-postgres.sh (runs in CI after terraform apply)
#!/usr/bin/env bash
set -euo pipefail

MAX_ATTEMPTS=30
SLEEP_SECONDS=10
ATTEMPT=0

echo "Waiting for Postgres on dev VM..."

while [ $ATTEMPT -lt $MAX_ATTEMPTS ]; do
  ATTEMPT=$((ATTEMPT + 1))

  if gcloud compute ssh dev-cvestream-db \
    --zone=us-east1-b \
    --tunnel-through-iap \
    --command="pg_isready -U cvestream -d cvestream_dev" \
    2>/dev/null; then
    echo "Postgres is ready (attempt ${ATTEMPT})"
    exit 0
  fi

  echo "Attempt ${ATTEMPT}/${MAX_ATTEMPTS} — Postgres not ready, waiting ${SLEEP_SECONDS}s..."
  sleep $SLEEP_SECONDS
done

echo "ERROR: Postgres did not become ready after $((MAX_ATTEMPTS * SLEEP_SECONDS)) seconds"
exit 1
```

This polls every 10 seconds for up to 5 minutes. If Postgres isn't up by then, something is wrong and the pipeline should fail (and teardown will still run).

The CI service account needs `roles/compute.instanceAdmin.v1` and `roles/iap.tunnelResourceAccessor` for this SSH check. See section 7.

### 4.4 Teardown

The `teardown-dev` job runs after integration tests, regardless of outcome:

```yaml
teardown-dev:
  runs-on: ubuntu-latest
  needs: [integration-tests]
  if: always()
  steps:
    - uses: actions/checkout@v4

    - uses: google-github-actions/auth@v2
      with:
        workload_identity_provider: ${{ secrets.WIF_PROVIDER }}
        service_account: ${{ secrets.WIF_SERVICE_ACCOUNT }}

    - uses: hashicorp/setup-terraform@v3

    - name: Destroy dev environment
      working-directory: terraform
      run: |
        terraform init \
          -backend-config="prefix=terraform/state/dev" \
          -reconfigure
        terraform destroy \
          -var-file=environments/dev.tfvars \
          -auto-approve
```

The `if: always()` is non-negotiable. Without it, a failed integration test leaves a running e2-micro VM that costs ~$0.0076/hour. That's cheap, but forgetting about it for a month is $5.50 — and more importantly, it blocks the free-tier e2-micro quota for prod if you accidentally have two VMs running.

### 4.5 Concurrent CI Runs

If two feature branches push simultaneously, both will try to create a dev environment with the same resource names. Terraform state locking (GCS backend) prevents concurrent applies — the second run blocks until the lock is released. But the problem is worse than a wait: if the first run is in `integration-tests` and the second run acquires the lock for its own `terraform apply`, it will modify or destroy resources the first run is actively using. The second run's `teardown-dev` could then destroy the first run's test infrastructure mid-test.

For this project, this is an acceptable risk — it's a solo-developer project and simultaneous feature branch pushes are unlikely. If it becomes an issue, the fix is to namespace dev resources by short SHA (e.g., `dev-${SHORT_SHA}-cvestream-db`) so each CI run gets its own isolated environment. That adds complexity — unique secret names, unique firewall tags, cleanup of orphaned resources if teardown fails — for a problem that doesn't exist yet.

---

## 5. Testing Strategy

### 5.1 Unit Tests

**When:** Every push to every branch.

**What they test:**
- Data transformation logic — NVD JSON normalization, CVSS vector parsing, CPE string decomposition, EPSS CSV parsing
- Composite risk score computation — given known CVSS, EPSS, and KEV inputs, verify the correct composite score
- API endpoint behavior — FastAPI `TestClient` against route handlers with mocked database calls
- Schema validation — Pydantic model serialization/deserialization for API responses
- Input validation — malformed CVE IDs, out-of-range CVSS scores, invalid date formats
- Migration logic — verify migration scripts produce the expected schema changes against an in-memory or temporary database (see section 10)

**What they don't test:** Anything that requires GCP infrastructure, a real database, or network access to external APIs.

**Execution:**

```yaml
- name: Run unit tests
  run: |
    pytest tests/unit/ \
      --cov=src \
      --cov-report=term-missing \
      --cov-report=xml:coverage.xml \
      -v
```

Coverage is reported in the CI output and as an XML artifact. A coverage badge in the README is optional but low-effort via a GitHub Action that parses `coverage.xml`.

**Dependencies:** Python packages only. No GCP SDK, no database driver at runtime (mocked). Unit tests run in under 30 seconds.

### 5.2 Integration Tests

**When:** After the ephemeral dev environment is running, Postgres is ready, and schema migrations have been applied. Feature branch pipeline only.

**What they test:**
- **Database operations:** Full write path — upsert CVE records, CVSS scores, affected products, and enrichment data into real Postgres. Verify reads return the expected shape. Confirm upsert idempotency by writing the same records twice and checking for no duplicates.
- **Pipeline end-to-end:** Trigger the dev pipeline Cloud Run service at `POST /run`. The integration test scopes the NVD pull to a narrow time window (e.g., last 24 hours) rather than running a full backfill — this keeps the test under 2 minutes instead of the 10+ minutes a full NVD pagination would take. The test verifies the pipeline fetches from NVD, KEV, and EPSS, writes records to the dev database, and logs the run in `ingest_logs`. This test hits real external APIs — if NVD is down, the test fails. That's intentional; the pipeline should handle source unavailability gracefully, and this test validates that behavior.
- **API responses:** Hit the dev API Cloud Run service endpoints — `GET /cves`, `GET /cves/{cve_id}`, `GET /cves/trending`, `GET /cves/stats`, `GET /health` — and validate response schemas, pagination behavior, and filter correctness.
- **API-database consistency:** After a pipeline run, verify that the API returns the records the pipeline just wrote. This validates the full write-then-read path through the actual infrastructure.

**Execution:**

The integration test suite needs the dev environment's Cloud Run URLs and database connection details. These come from Terraform outputs:

```bash
# After terraform apply, capture outputs
API_URL=$(terraform output -raw api_service_url)
PIPELINE_URL=$(terraform output -raw pipeline_service_url)
DB_HOST=$(terraform output -raw db_vm_external_ip)
```

These are passed to pytest as environment variables:

```yaml
- name: Run integration tests
  env:
    TEST_API_URL: ${{ steps.terraform-output.outputs.api_url }}
    TEST_PIPELINE_URL: ${{ steps.terraform-output.outputs.pipeline_url }}
    TEST_DB_HOST: ${{ steps.terraform-output.outputs.db_host }}
    TEST_DB_NAME: cvestream_dev
    TEST_DB_USER: cvestream
    TEST_DB_PASSWORD: ${{ steps.get-secret.outputs.db_password }}
  run: |
    pytest tests/integration/ -v --timeout=300
```

The `--timeout=300` (5 minutes) per test is generous but covers the worst case where an NVD request is slow or retried. The scoped time window on the NVD pull (see above) keeps typical runs well under this.

### 5.3 Smoke Tests

**When:** After production deployment. `deploy.yml` only.

**What they test:**
- `GET /health` returns `200` and includes `"status": "healthy"` (or equivalent)
- The response body contains a `last_pipeline_run` timestamp that is within the expected window (less than ~25 hours old, given the daily schedule). On the very first deployment — before any pipeline run has executed — this field will be null. The smoke test treats a null `last_pipeline_run` as passing only if the `ingest_logs` table is empty (no runs have ever occurred). After the first pipeline execution, a null or stale timestamp is a failure.
- `GET /cves?page_size=1` returns `200`. On the first deployment before any data is ingested, an empty result set (200 with zero results) is acceptable. After the first pipeline run, zero results is a failure.

Smoke tests are not comprehensive. They verify the deployment didn't break the service — not that all business logic is correct. That's what unit and integration tests are for.

**Execution:**

```yaml
- name: Smoke tests
  run: |
    API_URL=$(gcloud run services describe cvestream-api \
      --region=us-east1 \
      --format='value(status.url)')

    # Health check — status code and body
    HTTP_STATUS=$(curl -s -o /tmp/health.json -w "%{http_code}" "${API_URL}/health")
    if [ "$HTTP_STATUS" != "200" ]; then
      echo "FAIL: /health returned ${HTTP_STATUS}"
      exit 1
    fi
    if ! grep -q '"status"[[:space:]]*:[[:space:]]*"healthy"' /tmp/health.json; then
      echo "FAIL: /health did not report status healthy"
      cat /tmp/health.json
      exit 1
    fi

    # GET /cves must return 200 (empty result set is acceptable only on the
    # very first deploy before any pipeline run; see prose above)
    HTTP_STATUS=$(curl -s -o /dev/null -w "%{http_code}" "${API_URL}/cves?page_size=1")
    if [ "$HTTP_STATUS" != "200" ]; then
      echo "FAIL: /cves returned ${HTTP_STATUS}"
      exit 1
    fi

    echo "Smoke tests passed"
```

Keeping smoke tests as simple `curl` commands rather than a pytest suite is intentional. They have no Python dependencies, run in seconds, and are readable without context. A failing smoke test means something is fundamentally broken — you don't need a test framework to tell you that.

---

## 6. Deployment Flow

### 6.1 Production Deployment Sequencing

The production pipeline runs these steps in order:

1. **Terraform apply** — applies any infrastructure changes (new firewall rules, scheduler updates, Secret Manager changes, Cloud Run service configuration changes). This uses `terraform apply -var-file=environments/prod.tfvars -auto-approve`. The `-auto-approve` is acceptable because the PR review process is the human gate — by the time code is merged to `main`, it's been reviewed and the CI pipeline passed on the feature branch.

2. **Docker image push** — builds and pushes `api:<sha>` and `pipeline:<sha>` to Artifact Registry.

3. **Cloud Run deploy** — updates the Cloud Run services to the new image:

```bash
gcloud run deploy cvestream-api \
  --image=us-east1-docker.pkg.dev/<project-id>/cvestream/api:${GITHUB_SHA} \
  --region=us-east1

gcloud run deploy cvestream-pipeline \
  --image=us-east1-docker.pkg.dev/<project-id>/cvestream/pipeline:${GITHUB_SHA} \
  --region=us-east1
```

### 6.2 Why `gcloud run deploy` Instead of Terraform for Image Updates

Terraform manages the Cloud Run service *definition* — memory limits, concurrency, scaling, ingress rules, service account bindings, environment variables. These change rarely.

The container image tag changes on every deploy. If Terraform manages the image tag, then every deploy requires a `terraform apply` that diffs the entire infrastructure state just to update one field. Worse, it introduces a sequencing problem: you'd need to update the `pipeline_image` variable in the `.tfvars` file or pass it as a `-var` override before applying, which means the Terraform apply step depends on the Docker build step's output.

Using `gcloud run deploy` for image updates is faster (~10 seconds vs a full Terraform plan+apply cycle), avoids unnecessary infrastructure diffs, and cleanly separates infrastructure changes from application deployments. Terraform still defines the service; `gcloud` updates the running revision.

The trade-off: Terraform state will show the *original* image tag, not the currently deployed one. This means `terraform plan` will always show a diff on the image field. To prevent Terraform from reverting the image on the next `terraform apply`, the Cloud Run resource uses a `lifecycle` block:

```hcl
lifecycle {
  ignore_changes = [
    template[0].containers[0].image
  ]
}
```

This is a well-known pattern for Cloud Run + Terraform and it's the right call here.

### 6.3 Rollback

If a production deploy breaks (smoke tests fail), rollback is manual:

```bash
# Deploy the previous known-good image
gcloud run deploy cvestream-api \
  --image=us-east1-docker.pkg.dev/<project-id>/cvestream/api:<previous-sha> \
  --region=us-east1
```

Git SHAs as image tags make this straightforward — find the last good commit, use its SHA as the tag. No ambiguity about what `latest` used to be.

Automated rollback (detect smoke test failure → redeploy previous revision) is not implemented. The failure mode is rare enough and the manual fix fast enough that automation isn't justified.

**Schema and rollback:** because prod migrations are applied out-of-band (section 10.3), a `main` deploy never changes the schema — so an image rollback is a complete rollback, with no schema drift to reconcile. The one case requiring care is a hand-applied prod migration that an existing revision can't tolerate; while prod data is droppable this is a non-issue, and the backward-compatible sequencing for when it stops being one is deferred per section 10.4.

---

## 7. CI Service Account and Permissions

The CI pipeline authenticates as `cvestream-ci@<project-id>.iam.gserviceaccount.com`. This is a dedicated service account, separate from the runtime accounts (`cvestream-api`, `cvestream-pipeline`, `cvestream-scheduler`, `cvestream-vm`) defined in `02-infrastructure-plan.md`.

### 7.1 Required IAM Roles

| Role | Scope | Why |
|---|---|---|
| `roles/editor` | Project | Terraform needs broad permissions to create/destroy compute instances, Cloud Run services, scheduler jobs, etc. See note below. |
| `roles/iam.serviceAccountAdmin` | Project | Terraform manages the runtime service accounts |
| `roles/iam.serviceAccountUser` | Project | Required to deploy Cloud Run services that use other service accounts |
| `roles/secretmanager.admin` | Project | Terraform creates Secret Manager secret resources (not values) |
| `roles/artifactregistry.writer` | `cvestream` repository | Push Docker images |
| `roles/run.admin` | Project | Deploy new Cloud Run revisions via `gcloud run deploy` |
| `roles/compute.instanceAdmin.v1` | Project | SSH via IAP for Postgres readiness check and schema migrations |
| `roles/iap.tunnelResourceAccessor` | Project | IAP tunnel for SSH |
| `roles/storage.objectAdmin` | `cvestream-tfstate-*` bucket | Read/write Terraform state |

**A note on `roles/editor`:** This is broader than ideal. The blast radius is limited by two constraints: WIF restricts impersonation to this specific repository (the `attribute-condition` in section 3.4), and the GCP project contains only cvestream resources — there's nothing else to accidentally touch. A custom role scoped to the exact permissions Terraform needs for each resource type (~30+ individual permissions) would be more precise, but the maintenance cost of updating that role every time a new resource type is added to Terraform outweighs the security benefit in a single-purpose project. The [GCP Terraform provider docs](https://registry.terraform.io/providers/hashicorp/google/latest/docs/guides/getting_started#adding-credentials) document the custom role approach if tighter scoping is warranted later.

### 7.2 What the CI Account Does NOT Have

- No access to secret *values*. It can create the secret container via Terraform, but `roles/secretmanager.secretAccessor` is not granted. The CI account cannot read database passwords. (Exception: the CI pipeline needs to read the dev database password during ephemeral environment setup to pass it to integration tests. This is handled by granting `secretAccessor` on dev-namespaced secrets only — `cvestream-db-password-dev` and `cvestream-db-connection-string-dev` — not on production secrets.)
- No `roles/owner`. It cannot modify IAM policies on the project itself, manage billing, or delete the project.
- No service account key. Authentication is exclusively via Workload Identity Federation.

---

## 8. Commit Standards

### 8.1 Message Format

```
<type>: <concise description in imperative mood>

<optional body: explain WHY, not what — the diff shows the what>
```

### 8.2 Types

| Type | Use |
|---|---|
| `feat` | New functionality |
| `fix` | Bug fix |
| `infra` | Terraform or infrastructure changes |
| `ci` | CI/CD pipeline changes |
| `docs` | Documentation updates |
| `test` | Test additions or modifications |
| `refactor` | Code restructuring without behavior change |
| `chore` | Dependency updates, config changes, maintenance |

### 8.3 Rules

- One logical change per commit. No "fix everything" commits.
- Imperative mood: "add endpoint" not "added endpoint."
- The commit body explains *why*, not *what* — the diff already shows the what.
- Squash WIP commits before merging to `main`. Feature branches can be messy; `main` must not be.
- Never commit secrets. Git history is permanent. If a secret is accidentally committed, rotate it immediately — removing it from history is insufficient.

### 8.4 Pre-commit Checks

Recommended but not enforced in CI (these run locally via the `pre-commit` framework):

- **Secrets detection** — `gitleaks` or `detect-secrets` to catch accidental credential commits
- **Python linting** — `ruff` for formatting and lint
- **Terraform formatting** — `terraform fmt -check`
- **Trailing whitespace / EOF** — cosmetic but prevents noisy diffs

---

## 9. GitHub Actions Secrets and Variables

Stored as GitHub repository secrets (encrypted, not visible in logs):

| Secret | Value | Used By |
|---|---|---|
| `WIF_PROVIDER` | Workload Identity Provider resource name | `google-github-actions/auth` |
| `WIF_SERVICE_ACCOUNT` | `cvestream-ci@<project-id>.iam.gserviceaccount.com` | `google-github-actions/auth` |
| `GCP_PROJECT_ID` | GCP project ID | Terraform, `gcloud` commands |

That's three secrets. No database passwords, no API keys, no JSON key files. The CI account accesses GCP resources via WIF; runtime secrets are in Secret Manager and are accessed by the runtime service accounts, not by CI.

---

## 10. Schema Migration Strategy

### 10.1 The Problem

The infrastructure plan (`02-infrastructure-plan.md` section 3.4) establishes that the VM startup script creates the Postgres user and database, but does not manage the schema. Schema management — creating tables, adding columns, modifying indexes — belongs to the application layer. Without a migration strategy, schema changes require SSHing into the VM and running DDL by hand, which is error-prone and unauditable.

### 10.2 Approach: Alembic

Alembic (SQLAlchemy's migration tool) manages schema evolution. Migration scripts live in `src/migrations/` and are version-controlled alongside the application code.

```
src/
├── migrations/
│   ├── env.py              # Alembic environment config
│   ├── alembic.ini         # Alembic settings
│   └── versions/           # Migration scripts (auto-generated + hand-edited)
│       ├── 001_initial_schema.py
│       ├── 002_add_composite_risk_index.py
│       └── ...
```

Each migration script contains `upgrade()` and `downgrade()` functions. Alembic tracks which migrations have been applied via its own `alembic_version` table in the database.

**Initial schema creation** is itself a migration — `001_initial_schema.py` creates the `cves`, `cvss_scores`, `affected_products`, `enrichments`, and `ingest_logs` tables as defined in `01-project-overview.md` section 5. There is no separate "bootstrap" step.

### 10.3 Migration Execution

**Dev (automated).** After Postgres is ready on the dev VM, the CI pipeline runs migrations over the network before integration tests, using the dev database connection string:

```bash
DB_URL="postgresql://cvestream:${DEV_DB_PASSWORD}@${DEV_DB_HOST}:5432/cvestream_dev"
alembic -x db_url="${DB_URL}" upgrade head
```

Network execution keeps the migration close to where the scripts live (the CI runner) and avoids needing application code on the VM. There's no auth wrinkle here: dev CI legitimately holds the dev DB secret — section 7.2 grants `secretAccessor` on `cvestream-db-password-dev` to the CI account precisely so the ephemeral environment can be wired up and tested.

**Prod (manual, one-time).** There is no automated prod migration job. The initial schema — `001_initial_schema.py` — is applied to prod exactly once during initial provisioning, run from a laptop that has the prod DB password against the prod VM's external IP:

```bash
DB_URL="postgresql://cvestream:${PROD_DB_PASSWORD}@${PROD_VM_IP}:5432/cvestream"
alembic -x db_url="${DB_URL}" upgrade head
```

This is a provisioning step alongside the rest of section 6's initial bring-up, not part of the `main` deploy pipeline. CI never sees a prod database credential, which is what keeps section 7.2's "no prod secret access" guarantee clean and unqualified — there's no automated prod migration that would need one.

The cost of this choice is that the second migration onward can't ship through `git push` to `main` until an automated prod path is built. That's accepted: with one migration in existence, building that machinery now would be infrastructure with no caller. When a `002_*` actually lands, the prod migration job — and the secret-access question it reopens — gets designed then, against a real requirement instead of a hypothetical one.

### 10.4 Backward Compatibility

Keep migrations additive — new tables, new columns, new indexes. Non-additive changes (drops, renames, new `NOT NULL` constraints) need backward-compatible sequencing to avoid breaking a running deploy, but that regime is deferred until prod holds data worth preserving; until then the database is droppable and a bad migration costs nothing but a re-apply.

### 10.5 Local Development

Developers run migrations locally against their `docker-compose.yml` Postgres:

```bash
alembic upgrade head
```

New migrations are generated with:

```bash
alembic revision --autogenerate -m "add composite risk index"
```

Autogenerate compares the SQLAlchemy models in `src/models/` against the current database schema and produces a draft migration. The draft must be reviewed — autogenerate doesn't catch everything (e.g., data migrations, custom indexes) and sometimes generates unnecessary operations.
