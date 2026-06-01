# cvestream — Decisions & Repository Hygiene

> This file began as the master context document that fed the four planning docs (`01-project-overview.md` through `04-implementation-roadmap.md`). Those docs have since absorbed its architecture, data-model, infrastructure, CI/CD, and observability content in greater depth, so the duplicated material has been removed. What remains is what nothing else owns: the canonical repository layout (section 1), the consolidated decisions log (section 2), and the repository-hygiene / `.gitignore` rules that Phase 0 builds against (section 3). For commit-message format, branch naming, and pre-commit checks, see `03-cicd-plan.md` section 8 (and section 1 for branch naming).

---

## 1. Repository Structure (Planned)

```
/
├── docs/                          # Planning and architecture documents
│   ├── 01-project-overview.md     # Project overview & architecture
│   ├── 02-infrastructure-plan.md  # Infrastructure and Terraform plan
│   ├── 03-cicd-plan.md            # CI/CD and development workflow
│   └── 04-implementation-roadmap.md # Phased implementation plan
├── terraform/                     # All IaC
│   ├── modules/                   # Reusable Terraform modules
│   ├── environments/              # Environment-specific tfvars
│   ├── backend.tf                 # GCS remote state config
│   └── main.tf                    # Root module
├── src/                           # Application source code
│   ├── pipeline/                  # Data ingestion and transformation
│   ├── api/                       # FastAPI application
│   ├── models/                    # Database models / schema
│   ├── common/                    # Shared utilities
│   └── migrations/                # Alembic schema migrations
├── scripts/                       # Bash scripts
│   ├── setup-postgres.sh          # VM Postgres installation and config
│   ├── backup-db.sh               # Database backup script
│   └── ...
├── tests/                         # Test suite
│   ├── unit/
│   └── integration/
├── .github/
│   └── workflows/                 # GitHub Actions pipeline definitions
├── Dockerfile                     # API container definition
├── docker-compose.yml             # Local development
├── requirements.txt               # Python dependencies
└── README.md                      # Project documentation and architecture diagram
```

---

## 2. Key Decisions Log

This section documents decisions that were actively debated and the reasoning behind them, so downstream work doesn't re-litigate settled questions.

| Decision | Chosen Option | Rationale |
|----------|--------------|-----------|
| Database | PostgreSQL (self-hosted on Compute Engine) | Cloud SQL has no free tier. Self-hosting demonstrates infrastructure depth and requires more deliberate configuration. |
| NoSQL vs Relational | Relational | Postgres is the industry lingua franca. NoSQL (Firestore) signals "small app / Firebase ecosystem" — not the right fit for a structured enrichment model with joins. |
| Dev/Prod strategy | Ephemeral dev, persistent prod | GCP free tier only provides 1 free e2-micro. Ephemeral dev demonstrates a more sophisticated pattern than two static environments. |
| CI/CD platform | GitHub Actions | More universally recognized than Cloud Build. Generous free tier for public repos. |
| Frontend | None | The API is the product. FastAPI Swagger UI provides interactivity. A frontend would consume weeks and distract from the infrastructure story. |
| Data domain | CVE / vulnerability data | Freely available, updates regularly, ties to security background, three-source enrichment creates genuine data engineering complexity. Healthcare was considered but domain expertise is already demonstrated by current employment. |
| API framework | FastAPI | Auto-generated docs, type safety, async support, Python-native. |
| Container platform | Cloud Run | Free tier (2M requests/month), serverless, natural Docker deployment target. |
| API/pipeline split | Two Cloud Run services (`cvestream-api`, `cvestream-pipeline`) | The two have different resource profiles, timeouts, trigger mechanisms, and ingress rules. Running the pipeline as a background thread inside the API service would conflate them. See `02-infrastructure-plan.md` section 1.2. |
| Pipeline ingress/auth | `ingress=all` + authentication required (not internal-only) | Cloud Scheduler traffic isn't "internal," so internal-only ingress would block it. Lock down at the IAM layer (`run.invoker` token) instead of the network layer. A VPC connector would allow internal-only but costs ~$7/mo. See `02-infrastructure-plan.md` section 1.2. |
| Initial NVD backfill | Run out-of-band (by hand), not via the Cloud Run pipeline | The 250,000+ record backfill exceeds the pipeline service's 900s timeout under NVD's unauthenticated rate limit. Run once from the operator's machine at provisioning; the scheduled service does incremental deltas only. See `02-infrastructure-plan.md` section 6 step 10. |
| Terraform state | GCS remote backend | Demonstrates IaC maturity vs local state. Free within GCS limits. |
| Terraform env separation | Separate `.tfvars` + explicit `-var-file`, not workspaces | Workspaces share one backend bucket and make it easy to `apply` against the wrong environment. Explicit `-var-file` on every command is safer and more explicit. See `02-infrastructure-plan.md` section 2.2. |
| CI/CD → GCP auth | Workload Identity Federation (no SA keys) | Short-lived OIDC tokens scoped to the repo; no long-lived service-account key files to leak or rotate. See `03-cicd-plan.md` section 3.4. |
| Single vs multi environment | Multi (ephemeral) | Same Terraform configs, variable-driven. Shows IaC maturity through parameterization, not duplication. |

---

## 3. Repository Hygiene & Commit Standards

### 3.1 Philosophy

Every file in the repository should serve a clear purpose for someone who clones the repo — whether they're skimming the structure, reviewing the code, or trying to run the project locally. If a file exists only to support the original developer's personal workflow, it doesn't belong in the repository.

### 3.2 .gitignore Strategy

The `.gitignore` must be established before the first commit. Adding ignored files retroactively means they live in git history forever. Get this right from the start.

**Secrets and credentials** (never committed, under any circumstances):

- `.env`, `.env.*` — environment variable files
- `*.pem`, `*.key`, `*.crt` — TLS/SSL certificates and keys
- `credentials.json`, `service-account*.json` — GCP service account keys
- `terraform.tfvars` — environment-specific Terraform variables (contains real values)
- `*.tfstate`, `*.tfstate.backup` — Terraform state files (managed remotely in GCS, never local)
- `.terraform/` — Terraform provider cache and local plugin directory

**IDE and editor artifacts:**

- `.vscode/`, `.idea/`, `*.swp`, `*.swo` — editor configuration and swap files
- `.DS_Store`, `Thumbs.db` — OS-generated metadata

**Python artifacts:**

- `__pycache__/`, `*.pyc`, `*.pyo` — compiled bytecode
- `.pytest_cache/`, `.coverage`, `htmlcov/` — test artifacts
- `*.egg-info/`, `dist/`, `build/` — packaging artifacts
- `venv/`, `.venv/`, `env/` — virtual environments

**Docker artifacts:**

- `.docker/` — local Docker configuration

**Agentic AI context files:**

- `CLAUDE.md`, `AGENTS.md` — AI assistant context files specific to the developer's personal tooling workflow
- `.cursorrules`, `.cursor/` — Cursor editor configuration
- `.aider*` — Aider configuration
- `copilot-*` — GitHub Copilot workspace files

**Miscellaneous:**

- `scratch/`, `notes/`, `TODO.md` — personal developer notes and scratch work
- `*.log` — log output files
- `*.bak`, `*.tmp` — temporary and backup files

### 3.3 What SHOULD Be in the Repo

Conversely, these files are expected and their absence would look unprofessional:

- `README.md` — comprehensive project documentation
- `LICENSE` — an appropriate open source license
- `.gitignore` — the ignore rules themselves
- `docs/` — the planning and architecture documents
- `terraform.tfvars.example` — a template showing required variables with placeholder values, so someone can understand what's needed without seeing real credentials
- `docker-compose.yml` — local development setup
- `Makefile` or equivalent — common development commands documented in a runnable format
- `.github/workflows/` — CI/CD pipeline definitions
