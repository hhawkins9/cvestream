# Infrastructure Plan

> This document covers GCP resource provisioning, Terraform structure, environment strategy, networking, security, and secret management for cvestream. For system architecture and component rationale, see `01-project-overview.md`.

---

## 1. GCP Resource Inventory

All resources deploy to a single region. The free-tier e2-micro constraint forces this: `us-west1`, `us-central1`, or `us-east1` only. Pick one and make it a Terraform variable (`var.region`) applied consistently across all resources. Mixing regions adds latency for no benefit and risks accidentally exceeding free tier on the Compute Engine instance.

**Chosen region:** `us-east1` (South Carolina). Any of the three works; this is a deployment-time decision, not an architectural one.

### 1.1 Compute Engine — Database Host

| Property | Value |
|---|---|
| Machine type | `e2-micro` |
| OS | Ubuntu 22.04 LTS (stable, well-documented for Postgres setup) |
| Boot disk | 30 GB standard persistent disk (included in free tier) |
| Network tier | Standard (not Premium — no reason to pay for Premium egress) |
| Region/zone | `us-east1-b` |
| Static IP | None — an ephemeral external IP is used. Cloud Run has no VPC connector (rejected on cost, section 3.2), so it reaches Postgres over the VM's **external** IP, not an internal address. The connection string is rebuilt from the current external IP during provisioning (section 6, step 4). |
| Startup script | `scripts/setup-postgres.sh` — installs and configures Postgres on first boot |

The VM runs 24/7 in production. It is the only persistent compute resource.

One important constraint: GCP's free tier e2-micro quota is **one instance per billing account**, not per project. If you already have another e2-micro running in this account, this one incurs charges. Verify before provisioning.

### 1.2 Cloud Run — API and Pipeline

Two Cloud Run services:

**`cvestream-api`**
- Serves the FastAPI application
- Scales to zero when idle (default Cloud Run behavior)
- Min instances: 0 (cold starts are acceptable for a low-traffic API)
- Max instances: 1 (no need to scale beyond 1; this isn't serving production traffic)
- Memory: 256 MB (FastAPI + SQLAlchemy is well within this)
- CPU: 1 (default)
- Concurrency: 80 (Cloud Run default; fine for this workload)
- Ingress: all (publicly accessible)
- Authentication: none (public API — see security section)

**`cvestream-pipeline`**
- Runs the ingest pipeline as an HTTP-triggered job
- Cloud Scheduler POSTs to this service's `/run` endpoint to trigger execution
- Scales to zero between runs
- Min instances: 0
- Max instances: 1
- Memory: 512 MB (pipeline fetches and processes larger payloads than the API)
- CPU: 1
- Timeout: 900 seconds (15 minutes). This is sized for **incremental delta runs** — the daily scheduled job, which only pulls NVD records modified since the last run. The one-time initial backfill (250,000+ records, NVD-rate-limited) is **not** run through this service; it would exceed 900s. The backfill is a manual out-of-band bootstrap step (see `01-project-overview.md` section 4.1 and the provisioning sequence, section 6 step 10).
- Ingress: `all` — Cloud Scheduler's requests originate from Google's managed infrastructure, not the VPC, so they do **not** qualify as "internal" traffic. Setting internal-only would block the scheduler. Access is locked down at the IAM layer instead (next line), not the network layer.
- Authentication: **required** (the service is *not* deployed with public/unauthenticated access). Only callers holding a `roles/run.invoker` token can invoke it — that's the `cvestream-scheduler` service account and nothing else. The public cannot reach `/run` despite `ingress=all`.

Separating API and pipeline into distinct Cloud Run services is a hard requirement. They have different resource profiles, different trigger mechanisms, different timeout needs, and different ingress rules. Running the pipeline as a background thread inside the API service would be a mess.

### 1.3 Cloud Scheduler

One job: trigger the ingest pipeline daily.

| Property | Value |
|---|---|
| Schedule | `0 6 * * *` (06:00 UTC daily) |
| Target | HTTP POST to `cvestream-pipeline` Cloud Run service URL, path `/run` |
| Auth | OIDC token, service account with `roles/run.invoker` |
| Retry config | 3 attempts, exponential backoff |
| Time zone | UTC |

Schedule timing rationale: EPSS publishes its daily CSV early UTC morning. Running at 06:00 UTC ensures the latest EPSS data is available. NVD and KEV are always available, so timing for those is flexible.

Free tier allows 3 jobs — this uses 1.

### 1.4 Cloud Storage — Terraform State

One GCS bucket for Terraform remote state.

| Property | Value |
|---|---|
| Bucket name | `cvestream-tfstate-<project-id>` (globally unique; embed project ID) |
| Location | Same region as other resources (`us-east1`) |
| Storage class | Standard |
| Versioning | **Enabled** — required for Terraform state; allows rollback if state gets corrupted |
| Uniform bucket-level access | Enabled |
| Public access | Blocked |

State locking is handled natively by GCS when using the `gcs` Terraform backend — no DynamoDB table needed (that's AWS).

The bucket itself is the one resource that cannot be created by Terraform (chicken-and-egg: Terraform needs the backend to exist before it can run). Create it manually via `gcloud` once during initial project setup, then never touch it again:

```bash
gcloud storage buckets create gs://cvestream-tfstate-${PROJECT_ID} \
  --location=us-east1 \
  --uniform-bucket-level-access
gcloud storage buckets update gs://cvestream-tfstate-${PROJECT_ID} \
  --versioning
```

### 1.5 Artifact Registry — Container Images

One repository for Docker images.

| Property | Value |
|---|---|
| Repository name | `cvestream` |
| Format | Docker |
| Location | `us-east1` |
| Cleanup policy | Keep latest 3 tagged images (prevents storage creep) |

Image naming convention:
- `us-east1-docker.pkg.dev/<project-id>/cvestream/api:<git-sha>`
- `us-east1-docker.pkg.dev/<project-id>/cvestream/pipeline:<git-sha>`

Tags are git SHAs, not `latest`. `latest` is ambiguous and makes rollbacks harder.

### 1.6 Secret Manager

Secrets required:

| Secret name | Contents | Consumers |
|---|---|---|
| `cvestream-db-password` | PostgreSQL password for the `cvestream` application user | Pipeline Cloud Run |
| `cvestream-db-connection-string` | Full connection string: `postgresql://user:pass@host:5432/dbname` | Pipeline Cloud Run, API Cloud Run |

Two secrets instead of one because the connection string includes the password (convenient for SQLAlchemy's `create_engine()`), and having the password separately makes rotation easier without needing to update both simultaneously.

Secret access follows least-privilege: the API service account gets `cvestream-db-connection-string` only; the pipeline service account gets both. All bindings are resource-level, not project-wide (see section 3.3).

Free tier: 6 active secret versions, 10K access operations/month. Two secrets with minimal rotation stays well within this.

### 1.7 Cloud Logging and Monitoring

No additional resource provisioning needed — both are automatically enabled for GCP projects. The relevant configuration is in the application code (structured JSON logging) and optionally in Terraform for any custom log-based metrics or alerting policies.

For this project, no alerting is configured — the operational overhead isn't justified. Log-based monitoring via the Cloud Logging console is sufficient.

---

## 2. Terraform Structure

### 2.1 Module Layout

```
terraform/
├── main.tf                          # Root module: calls all child modules
├── variables.tf                     # Input variable declarations
├── outputs.tf                       # Output values (VM IP, Cloud Run URLs, etc.)
├── backend.tf                       # GCS remote state configuration
├── terraform.tfvars.example         # Template for required variables (committed)
├── environments/
│   ├── prod.tfvars                  # Production values (NOT committed — gitignored)
│   └── dev.tfvars                   # Dev/ephemeral values (NOT committed — gitignored)
└── modules/
    ├── compute/                     # Compute Engine VM + disk + startup script
    │   ├── main.tf
    │   ├── variables.tf
    │   └── outputs.tf
    ├── cloud_run/                   # Cloud Run services (API + pipeline)
    │   ├── main.tf
    │   ├── variables.tf
    │   └── outputs.tf
    ├── scheduler/                   # Cloud Scheduler job
    │   ├── main.tf
    │   ├── variables.tf
    │   └── outputs.tf
    ├── secrets/                     # Secret Manager secrets + IAM bindings
    │   ├── main.tf
    │   ├── variables.tf
    │   └── outputs.tf
    ├── artifact_registry/                     # Artifact Registry repository
    │   ├── main.tf
    │   ├── variables.tf
    │   └── outputs.tf
    └── iam/                         # Service accounts + IAM role bindings
        ├── main.tf
        ├── variables.tf
        └── outputs.tf
```

Each module encapsulates one logical infrastructure concern. The root `main.tf` wires them together. Outputs from one module (e.g., the VM's internal IP from `compute`) become inputs to another (e.g., the database connection string built in `secrets`).

### 2.2 Environment Differentiation

The same module code deploys to both prod and the ephemeral dev environment. Environment-specific values live entirely in `.tfvars` files:

```hcl
# environments/prod.tfvars
environment     = "prod"
region          = "us-east1"
zone            = "us-east1-b"
project_id      = "cvestream-prod"
db_name         = "cvestream"
api_service_name     = "cvestream-api"
pipeline_service_name = "cvestream-pipeline"
```

```hcl
# environments/dev.tfvars
environment     = "dev"
region          = "us-east1"
zone            = "us-east1-b"
project_id      = "cvestream-prod"   # Same project, different resource names
db_name         = "cvestream_dev"
api_service_name     = "cvestream-api-dev"
pipeline_service_name = "cvestream-pipeline-dev"
```

Both environments live in the same GCP project. Resource names are namespaced by environment prefix/suffix so they coexist without collision. Using the same project avoids the overhead of managing cross-project IAM and billing.

Terraform workspaces are explicitly **not used** here. Workspaces share a single backend bucket with namespace-isolated state, which makes it easy to accidentally `apply` against the wrong environment. Separate `.tfvars` files with explicit `-var-file` flags on every command are safer and more explicit:

```bash
# Deploy prod
terraform apply -var-file=environments/prod.tfvars

# Deploy ephemeral dev
terraform apply -var-file=environments/dev.tfvars

# Destroy ephemeral dev
terraform destroy -var-file=environments/dev.tfvars
```

### 2.3 Remote State Configuration

```hcl
# backend.tf
terraform {
  backend "gcs" {
    bucket = "cvestream-tfstate-<project-id>"
    prefix = "terraform/state/prod"  # Default; overridden per environment via -backend-config
  }
}
```

State files are stored at:
- `terraform/state/prod/default.tfstate`
- `terraform/state/dev/default.tfstate`

The `prefix` in `backend.tf` defaults to `prod`. CI runs targeting the ephemeral dev environment override it explicitly via `-backend-config`:

```bash
# Deploy prod (uses backend.tf default prefix)
terraform init
terraform apply -var-file=environments/prod.tfvars

# Deploy ephemeral dev (override prefix to isolate dev state)
terraform init -backend-config="prefix=terraform/state/dev" -reconfigure
terraform apply -var-file=environments/dev.tfvars

# Destroy ephemeral dev
terraform destroy -var-file=environments/dev.tfvars
```

### 2.4 Key Terraform Resources

Notable resources and their module homes:

```hcl
# modules/compute/main.tf
resource "google_compute_instance" "db" {
  name         = "${var.environment}-cvestream-db"
  machine_type = "e2-micro"
  zone         = var.zone

  boot_disk {
    initialize_params {
      image = "ubuntu-os-cloud/ubuntu-2204-lts"
      size  = 30
      type  = "pd-standard"
    }
  }

  network_interface {
    network = "default"
    access_config {}  # Ephemeral external IP for initial setup; lockdown via firewall rules
  }

  metadata = {
    startup-script = file("${path.module}/../../scripts/setup-postgres.sh")
  }

  tags = ["cvestream-db", var.environment]

  service_account {
    email  = var.vm_service_account_email
    scopes = ["cloud-platform"]
  }
}
```

```hcl
# modules/cloud_run/main.tf
resource "google_cloud_run_v2_service" "api" {
  name     = var.api_service_name
  location = var.region
  ingress  = "INGRESS_TRAFFIC_ALL"

  template {
    service_account = google_service_account.api.email

    containers {
      image = var.api_image

      resources {
        limits = {
          memory = "256Mi"
          cpu    = "1"
        }
      }

      env {
        name = "DB_CONNECTION_STRING"
        value_source {
          secret_key_ref {
            secret  = var.db_connection_string_secret
            version = "latest"
          }
        }
      }
    }

    scaling {
      min_instance_count = 0
      max_instance_count = 1
    }
  }
}
```

```hcl
# modules/cloud_run/main.tf (pipeline service)
resource "google_cloud_run_v2_service" "pipeline" {
  name     = var.pipeline_service_name
  location = var.region
  ingress  = "INGRESS_TRAFFIC_ALL"  # Scheduler isn't "internal" traffic; lock down via IAM (auth required), not ingress

  template {
    service_account = google_service_account.pipeline.email
    timeout         = "900s"

    containers {
      image = var.pipeline_image

      resources {
        limits = {
          memory = "512Mi"
          cpu    = "1"
        }
      }
    }

    scaling {
      min_instance_count = 0
      max_instance_count = 1
    }
  }
}
```

---

## 3. Networking and Security

### 3.1 Network Architecture

The default VPC is used. No custom VPC, no subnets, no VPC peering. The complexity is unnecessary for a single VM and two Cloud Run services, and the default VPC behaves predictably.

Firewall rules are the primary access control mechanism for the Compute Engine VM.

### 3.2 Firewall Rules

The VM needs to accept PostgreSQL connections from Cloud Run services and SSH access for administration. Everything else is denied.

| Rule name | Direction | Protocol/Port | Source | Target |
|---|---|---|---|---|
| `allow-ssh-admin` | Ingress | TCP 22 | Your admin IP (or IAP range: `35.235.240.0/20`) | Tag: `cvestream-db` |
| `allow-postgres-cloudrun` | Ingress | TCP 5432 | Cloud Run outbound IPs (see below) | Tag: `cvestream-db` |
| `deny-all-ingress` | Ingress | All | All | Tag: `cvestream-db` |

The Cloud Run → PostgreSQL connection has no clean free-tier solution. The right answer — a Serverless VPC Access connector — costs ~$7/month and breaks the free-tier constraint. Cloud NAT for static outbound IPs costs ~$0.004/hour. Both are off the table.

The chosen approach: allow TCP 5432 from `0.0.0.0/0` in the firewall rule, and enforce authentication at the Postgres level (`scram-sha-256` in `pg_hba.conf`, strong generated password stored in Secret Manager). The threat model is a brute-forced Postgres password; that's mitigated by password strength and Postgres's connection rate limiting. This trade-off is explicitly documented in section 7.

For SSH access, use **Identity-Aware Proxy (IAP) tunneling** rather than allowing port 22 from a personal IP:

```bash
gcloud compute ssh cvestream-db --tunnel-through-iap
```

IAP tunneling routes SSH through Google's infrastructure without exposing port 22 to the internet. The firewall rule allows TCP 22 from `35.235.240.0/20` (IAP's CIDR range) only.

### 3.3 Service Accounts

Three service accounts, following least-privilege:

**`cvestream-api@<project>.iam.gserviceaccount.com`**
- `roles/secretmanager.secretAccessor` on `cvestream-db-connection-string` (resource-level, not project-level)
- `roles/logging.logWriter` (project-level — needed to write to Cloud Logging)

**`cvestream-pipeline@<project>.iam.gserviceaccount.com`**
- `roles/secretmanager.secretAccessor` on `cvestream-db-password` and `cvestream-db-connection-string` (resource-level, not project-level)
- `roles/logging.logWriter`

**`cvestream-scheduler@<project>.iam.gserviceaccount.com`**
- `roles/run.invoker` on `cvestream-pipeline` Cloud Run service only
- No other permissions

**`cvestream-vm@<project>.iam.gserviceaccount.com`**
- `roles/secretmanager.secretAccessor` on `cvestream-db-password` (resource-level)
- Attached to the Compute Engine instance via `service_account` block in the `compute` module
- No other permissions

The CI/CD pipeline (GitHub Actions) needs its own service account for deploying infrastructure and pushing images. That's covered in `03-cicd-plan.md`.

No service account keys are generated or downloaded. All authentication uses workload identity or short-lived tokens where possible. For GitHub Actions → GCP, use Workload Identity Federation (see `03-cicd-plan.md`).

### 3.4 PostgreSQL Configuration

Postgres is installed and configured by `scripts/setup-postgres.sh`, which runs as the VM's startup script. The script must be idempotent — it may run more than once if the VM is stopped and restarted.

Key configuration:
- PostgreSQL version: 15 (current stable)
- Bind address: `0.0.0.0` (listens on all interfaces, access controlled by firewall + `pg_hba.conf`)
- `pg_hba.conf`: require `scram-sha-256` auth for all non-local connections
- Application user: `cvestream` with a strong generated password (stored in Secret Manager)
- No `postgres` superuser remote access
- `max_connections`: 20 (e2-micro has 1 GB RAM; don't overcommit connections)

The startup script retrieves the database password from Secret Manager at runtime using the VM's attached service account. The VM service account is granted `roles/secretmanager.secretAccessor` on `cvestream-db-password`. The script fetches the password before the Postgres user creation step — this requires `google-cloud-cli` installed on the VM alongside Postgres:

```bash
# Fetch DB password from Secret Manager
DB_PASSWORD=$(gcloud secrets versions access latest \
  --secret="cvestream-db-password")
```
**setup postgres script**
`setup-postgres.sh` skeleton:

```bash
#!/usr/bin/env bash
set -euo pipefail

# Install Postgres if not already installed
if ! dpkg -l postgresql-15 &>/dev/null; then
  apt-get update -qq
  apt-get install -y postgresql-15 google-cloud-cli
fi

# Ensure Postgres is running
systemctl enable postgresql
systemctl start postgresql

# Configure listen address (idempotent sed)
sed -i "s/#listen_addresses = 'localhost'/listen_addresses = '*'/" \
  /etc/postgresql/15/main/postgresql.conf

# Configure pg_hba.conf — add rule only if not already present
if ! grep -q "host    cvestream    cvestream" /etc/postgresql/15/main/pg_hba.conf; then
  cat >> /etc/postgresql/15/main/pg_hba.conf <<EOF
host    cvestream    cvestream    0.0.0.0/0    scram-sha-256
EOF
fi

systemctl restart postgresql

# Create user and database if they don't already exist
# Password injected from Secret Manager via instance metadata or passed as env var
sudo -u postgres psql <<SQL
DO \$\$
BEGIN
  IF NOT EXISTS (SELECT FROM pg_roles WHERE rolname = 'cvestream') THEN
    CREATE USER cvestream WITH PASSWORD '${DB_PASSWORD}';
  END IF;
END
\$\$;

SELECT 'CREATE DATABASE cvestream OWNER cvestream'
WHERE NOT EXISTS (SELECT FROM pg_database WHERE datname = 'cvestream')\gexec

GRANT ALL PRIVILEGES ON DATABASE cvestream TO cvestream;
SQL
```

The database schema (DDL) is not applied by this script. The script's job is to get a running Postgres instance with the right user and database — schema management belongs to the application layer and is handled by Alembic, applied by hand during initial provisioning (see section 6, step 7, and `03-cicd-plan.md` section 10.3).

---

## 4. Secret Management

### 4.1 Secret Creation and Rotation

Secrets are created in Secret Manager via Terraform, but their *values* are not managed by Terraform. Storing secret values in Terraform state would expose them in plaintext in the GCS backend. Instead:

1. Terraform creates the secret resource (the container).
2. The initial value is set manually via `gcloud` or the console.
3. Subsequent rotations are also manual (or automated if warranted).

```bash
# Create secret value after Terraform creates the secret resource
echo -n "$(openssl rand -base64 32)" | \
  gcloud secrets versions add cvestream-db-password --data-file=-
```

For the connection string:

```bash
echo -n "postgresql://cvestream:<password>@<vm-external-ip>:5432/cvestream" | \
  gcloud secrets versions add cvestream-db-connection-string --data-file=-
```

### 4.2 Secret Access at Runtime

Cloud Run services access secrets via environment variables injected at container startup (as shown in the Terraform resource above — `value_source.secret_key_ref`). The container sees `DB_CONNECTION_STRING` as a normal environment variable; it doesn't need to call the Secret Manager API directly.

This is preferable to having the application call Secret Manager at startup: fewer API calls, simpler application code, and no Secret Manager SDK dependency in the application.

### 4.3 Local Development

Developers working locally use a `.env` file (gitignored) or a local Postgres instance via `docker-compose.yml`. They do **not** connect to production Postgres. Local dev credentials are not stored in Secret Manager.

```yaml
# docker-compose.yml (excerpt)
services:
  db:
    image: postgres:15
    environment:
      POSTGRES_USER: cvestream
      POSTGRES_PASSWORD: localdev
      POSTGRES_DB: cvestream
    ports:
      - "5432:5432"
```

---

## 5. Observability Infrastructure

### 5.1 Logging

Structured JSON logs from the API and pipeline flow to Cloud Logging automatically when running on Cloud Run — Cloud Run captures stdout/stderr and forwards to Cloud Logging with no additional configuration.

Log format emitted by the application:

```json
{
  "severity": "INFO",
  "timestamp": "2025-06-01T06:12:34Z",
  "service": "pipeline",
  "pipeline_stage": "nvd_ingest",
  "cves_processed": 142,
  "cves_inserted": 12,
  "cves_updated": 130,
  "run_id": "a3f2c1d8-..."
}
```

Cloud Logging parses the `severity` field automatically. The remaining fields are queryable in Log Explorer using filter syntax like `jsonPayload.pipeline_stage="nvd_ingest"`.

### 5.2 Monitoring

No custom dashboards or alerting policies are provisioned. Cloud Run and Compute Engine emit metrics to Cloud Monitoring automatically:

- Cloud Run: request count, latency, error rate, instance count
- Compute Engine: CPU utilization, memory utilization, disk I/O

These are visible in the Cloud Monitoring console without any configuration. Adding Terraform resources for dashboards or alert policies is deferred — it's infrastructure overhead that adds complexity without proportional value at this scale.

---

## 6. Initial Provisioning Sequence

Order matters. Some resources have dependencies that Terraform can't fully infer.

1. **Create GCS bucket for Terraform state** (manual — one-time, outside Terraform):
```bash
   gcloud storage buckets create gs://cvestream-tfstate-${PROJECT_ID} \
     --location=us-east1 --uniform-bucket-level-access
   gcloud storage buckets update gs://cvestream-tfstate-${PROJECT_ID} --versioning
```

2. **Enable required GCP APIs** (can be done via Terraform `google_project_service` resources, or manually):
   - `compute.googleapis.com`
   - `run.googleapis.com`
   - `cloudscheduler.googleapis.com`
   - `secretmanager.googleapis.com`
   - `artifactregistry.googleapis.com`
   - `iap.googleapis.com`

3. **Terraform apply — secrets module only** (VM startup script needs the secret to exist before the VM boots):
```bash
   terraform apply -var-file=environments/prod.tfvars -target=module.secrets
```

4. **Set secret values** (must happen before VM boots in step 5):
```bash
   # Generate and store DB password
   DB_PASS=$(openssl rand -base64 32)
   echo -n "$DB_PASS" | gcloud secrets versions add cvestream-db-password --data-file=-
```
   The connection string secret requires the VM's external IP, which isn't known until after step 5. Set it after:
```bash
   VM_IP=$(terraform output -raw db_vm_external_ip)
   echo -n "postgresql://cvestream:${DB_PASS}@${VM_IP}:5432/cvestream" | \
     gcloud secrets versions add cvestream-db-connection-string --data-file=-
```

5. **Terraform apply — remaining resources** (VM boots and runs startup script, which pulls the password from Secret Manager):
```bash
   terraform apply -var-file=environments/prod.tfvars
```

6. **Verify VM startup script completion** — SSH via IAP and confirm Postgres is running:
```bash
   gcloud compute ssh cvestream-db --tunnel-through-iap -- "systemctl status postgresql"
```

7. **Apply the initial schema** — run Alembic from the operator's local machine against the prod VM's external IP, using the prod DB password set in step 4. This is the only place the prod schema gets created; there is no automated prod migration job (see `03-cicd-plan.md` section 10.3):
```bash
   VM_IP=$(terraform output -raw db_vm_external_ip)
   DB_URL="postgresql://cvestream:${DB_PASS}@${VM_IP}:5432/cvestream"
   alembic -x db_url="${DB_URL}" upgrade head
```
   This is a one-time bootstrap. Subsequent schema changes, if any, are a future concern — not part of the standard `main` deploy.

8. **Build and push initial Docker images** — done **manually** during this bring-up (Phase 4 in `04-implementation-roadmap.md`), not by CI. CI/CD automates this later (Phase 5), but the first images are built and pushed by hand so the manual path is proven before it's automated:
```bash
   docker build -t us-east1-docker.pkg.dev/${PROJECT_ID}/cvestream/api:$(git rev-parse --short HEAD) -f Dockerfile.api .
   docker build -t us-east1-docker.pkg.dev/${PROJECT_ID}/cvestream/pipeline:$(git rev-parse --short HEAD) -f Dockerfile.pipeline .
   docker push us-east1-docker.pkg.dev/${PROJECT_ID}/cvestream/api:$(git rev-parse --short HEAD)
   docker push us-east1-docker.pkg.dev/${PROJECT_ID}/cvestream/pipeline:$(git rev-parse --short HEAD)
```

9. **Deploy Cloud Run services** — also **manual** at this stage, via `gcloud run deploy` against the pushed image tags (`03-cicd-plan.md` section 6.1). CI automates it in Phase 5.

10. **Run the initial NVD backfill (out-of-band)** — the first load is a full NVD backfill of 250,000+ records, which is NVD-rate-limited and will exceed the pipeline service's 900s timeout. So it is **not** run through the `cvestream-pipeline` Cloud Run service. Instead, run the same pipeline code in backfill mode from the operator's laptop (or on the VM over SSH) against the prod database. This writes the initial dataset to all five tables and records the run in `ingest_logs`. Every *subsequent* run is an incremental delta, which the scheduled Cloud Run pipeline handles within its timeout:
```bash
   VM_IP=$(terraform output -raw db_vm_external_ip)
   DB_URL="postgresql://cvestream:${DB_PASS}@${VM_IP}:5432/cvestream" \
     python -m src.pipeline --mode=backfill
```

11. **Verify end-to-end** — fire the Cloud Scheduler job (or an authenticated POST to `cvestream-pipeline`'s `/run`) to confirm an *incremental* run works through Cloud Run, then hit `GET /health` and confirm a real `last_pipeline_run` timestamp.

---

## 7. Known Constraints and Trade-offs

**Single e2-micro per billing account.** The free tier e2-micro quota is account-wide, not project-wide. If another e2-micro exists in the billing account, the second one incurs charges (~$6/month). Verify before provisioning prod.

**No managed database.** Self-hosting Postgres means the VM restart, Postgres crash, or disk failure requires manual intervention. There's no automated failover, no managed backups beyond what `scripts/backup-db.sh` does, and no point-in-time recovery. This is acceptable at this scale and budget; it would not be acceptable for production data.

**Postgres exposed to internet.** The security trade-off in section 3.2 is real. Firewall-plus-password-auth is the pragmatic choice given the free-tier constraint, but it's worth documenting: the right answer for a production system would be Serverless VPC Access connector or Cloud SQL.

**Cloud Run cold starts.** The API service scales to zero, meaning the first request after idle time incurs a cold start (~1–3 seconds for a Python FastAPI container). This is fine for a low-traffic API but would not be acceptable for a latency-sensitive service.

**No database connection pooling.** Cloud Run can spin up multiple container instances (capped at 1 in this config, but still), each with their own SQLAlchemy connection pool. At max_connections=20 on an e2-micro, this is fine at the current scale. If concurrency requirements change, pgBouncer on the VM would be the solution.