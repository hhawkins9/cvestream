# 05 — Runbook Plan

> **What this document covers:** What the cvestream operational runbook should contain, how to build it, and when in the implementation process to have AI generate it.

> **Why this document exists:** Structured logging and monitoring surface problems; a runbook defines what to do about them. Without operational procedures, observability infrastructure has no payoff — you can see that something is wrong but have no documented path to resolving it.

---

## 1. What the Runbook Is (and Isn't)

The runbook is a single markdown file — `docs/runbook.md` — that lives in the repository alongside the architecture docs. It documents how to operate cvestream in production: how to diagnose common failures, how to recover from them, and how to perform routine maintenance on a self-hosted Postgres instance running on an e2-micro.

It is not a tutorial. It assumes the reader has context on the architecture (they can read `01-project-overview.md` for that). It's written for the operator, not the learner.

It is not exhaustive incident response documentation. This is a small-scale system, not a Fortune 500 production system. The runbook covers the failure modes that actually exist in this architecture, not hypothetical enterprise scenarios.

---

## 2. Why a Runbook Belongs Here

For a system like cvestream — self-hosted Postgres, two Cloud Run services, a Cloud Scheduler trigger — the failure surface is specific and bounded. A runbook:

- Records the actual failure modes of *this* architecture, not generic advice
- Provides actionable diagnostic steps rather than general guidance
- Treats a free-tier VM as real infrastructure, with real failure scenarios
- Makes the system operatable by anyone who can read the architecture docs

---

## 3. Runbook Scope

The runbook covers five categories, each mapped directly to the components in this architecture.

### 3.1 Pipeline Failures

The ingest pipeline (NVD, KEV, EPSS) is the most likely thing to break. External APIs go down, change formats, or rate-limit. These are not bugs — they're expected operational realities.

Sections needed:

- **Pipeline run didn't start** — Cloud Scheduler misconfiguration, Cloud Run invocation failure, IAM permission issues. Diagnosis via Cloud Scheduler logs and Cloud Run invocation history.
- **Pipeline started but failed** — Source API returned errors, unexpected data format, database connection refused. Diagnosis via `ingest_logs` table and structured logs in Cloud Logging. Include specific log queries.
- **Pipeline completed but data looks wrong** — Record counts are abnormally low, enrichment join produced nulls, composite risk scores are missing. Diagnosis via `ingest_logs` record counts and spot-check SQL queries.
- **NVD API-specific issues** — Rate limiting (NVD has strict rate limits), API version changes, pagination edge cases.
- **EPSS/KEV source-specific issues** — CSV format changes (EPSS), feed URL changes (KEV), stale data detection.
- **Manual re-run procedure** — How to trigger a pipeline run outside the schedule, how to target a specific source, how to backfill after an outage.

### 3.2 Database Operations

Self-hosted Postgres on an e2-micro is the component with the most operational surface area. This is where the runbook earns its keep.

Sections needed:

- **Postgres is down** — How to SSH into the Compute Engine VM, check `systemctl status postgresql`, review Postgres logs at the actual log path, restart the service. What to check if it won't start (disk full, corrupted WAL, config error).
- **Disk space** — The e2-micro gets 30 GB. How to check usage, what's consuming space (WAL files, table bloat, logs), how to reclaim it. Include the specific commands — `df -h`, `du -sh /var/lib/postgresql/`, `VACUUM FULL` with caveats about locking.
- **Connection issues** — Cloud Run can't reach Postgres. Check `pg_hba.conf`, verify firewall rules (VPC firewall in GCP), confirm the VM's internal IP hasn't changed, test connectivity from Cloud Run.
- **Performance** — Slow queries on an e2-micro are expected under load. How to identify them (`pg_stat_statements` if enabled, slow query log), what indexes exist, when to `ANALYZE`.
- **Backup and restore** — Reference the `backup-db.sh` script. Where backups are stored, how to restore from a backup, how to verify a backup is valid. Recovery time expectations on an e2-micro.
- **Postgres version upgrades** — Brief procedure since this will eventually be needed. Dump, upgrade packages, restore.

### 3.3 API (Cloud Run) Issues

Cloud Run is managed infrastructure, so the operational surface is smaller. But things still break.

Sections needed:

- **Service won't deploy** — Container build failures, image push failures to Artifact Registry, Cloud Run deployment errors. Check GitHub Actions logs first, then Cloud Build logs if applicable, then Cloud Run revision history.
- **Service is deployed but returning errors** — 5xx errors from Cloud Run. Check Cloud Run logs (not application logs — the platform logs). Common causes: container crash loop, database connection timeout, cold start timeout.
- **Service is slow** — Cold start latency on Cloud Run's free tier (no minimum instances). Explain this is expected behavior, not a bug. Document typical cold start times for the FastAPI container.
- **Health check endpoint** — What `/health` checks, what each failure mode means, how to interpret partial health (API up but database unreachable).

### 3.4 Infrastructure (Terraform / GCP)

Sections needed:

- **Terraform state issues** — State lock stuck (GCS backend), state drift (manual changes in console), how to run `terraform plan` to detect drift without applying.
- **VM disappeared or was preempted** — The e2-micro is not preemptible, but GCP maintenance events happen. How to check VM status, how Terraform would recreate it, what data loss means if the disk was lost (answer: re-run the pipeline, data is re-ingestible).
- **Free tier budget alerts** — How to verify you're still within free tier limits. Which GCP billing reports to check. What triggers costs (second e2-micro, egress, Cloud SQL accidentally provisioned).
- **Secret rotation** — How to rotate database credentials in Secret Manager, update the Postgres user, and redeploy Cloud Run to pick up the new secret.

### 3.5 Routine Maintenance

Sections needed:

- **Scheduled tasks** — What the Cloud Scheduler job does, how to verify it's running, how to check the last successful execution.
- **Data hygiene** — Whether old CVE data should be pruned (probably not — the full dataset is small), how to check table sizes, when to run `VACUUM`.
- **Dependency updates** — Python packages, Postgres minor versions, Terraform provider versions. Not a detailed procedure, just a reminder that these exist and a pointer to the CI pipeline for validation.
- **Log retention** — Cloud Logging default retention, whether custom retention policies are set, cost implications of log volume growth.

---

## 4. Runbook Format

Each operational section follows a consistent structure:

```
### [Problem Title]

**Symptoms:** What you'd see — error messages, alert content, or user-visible behavior.

**Diagnosis:**
1. Step-by-step commands to identify the root cause
2. Include specific log queries, SQL, or gcloud commands
3. Reference exact file paths and service names

**Resolution:**
1. Step-by-step fix
2. Include rollback steps if the fix could make things worse

**Prevention:** What (if anything) prevents recurrence — monitoring alert, code change, config update.
```

This format mirrors standard production runbook structure: symptoms first so you can confirm you're in the right section, diagnosis before resolution so you understand the failure before acting on it, and prevention last because it only matters once the immediate problem is resolved.

---

## 5. When to Build the Runbook

### 5.1 The Timing Problem

A runbook written before the system exists is fiction. It's full of guesses about log paths, error messages, and failure modes that may not match reality. A runbook written from actual operational experience is useful.

But waiting until the very end means it gets skipped when energy runs out.

### 5.2 The Approach: Build It in Two Passes

**Pass 1 — Skeleton (during implementation, Phase 3 of the roadmap)**

After the infrastructure is standing and the pipeline runs end-to-end at least once, create the runbook skeleton. At this point you know:

- Actual file paths on the VM (`/var/lib/postgresql/`, log locations)
- Actual GCP resource names and project structure
- Actual error messages you've already encountered during setup
- Actual `gcloud` commands that work against your project

The skeleton has all the section headers from section 3 above, but the content is sparse — just enough to capture what you've already learned by building the thing. This is a 30-minute task, not a day-long writing project.

Commit: `docs: add runbook skeleton with initial operational procedures`

**Pass 2 — Full Runbook (after the system has been running in prod for at least a week)**

This is when you bring in AI to flesh out the runbook. By this point you have:

- Real `ingest_logs` data showing successful and (likely) failed pipeline runs
- Real Cloud Logging entries you can reference
- Real performance characteristics of the API on Cloud Run
- A mental model of what actually breaks vs. what you *thought* would break

### 5.3 Specifically When to Have AI Write the Runbook

**Trigger:** The system has completed at least 5-7 scheduled pipeline runs in production, the API has served real requests, and you've encountered at least one real operational issue (even a small one).

**What to give the AI:**

- The runbook skeleton from Pass 1
- The project context document (for architecture understanding)
- The actual Terraform configuration (for resource names, regions, service accounts)
- The actual `setup-postgres.sh` and `backup-db.sh` scripts (for real paths and commands)
- Sample structured log output from a successful and failed pipeline run
- The `ingest_logs` schema and a few sample rows
- The FastAPI `/health` endpoint implementation
- Any real incidents or issues encountered during the first week of operation — even minor ones

**What to ask for:**

- Fill out every section of the skeleton using the actual infrastructure details provided
- Write specific `gcloud` commands using the real project ID and resource names
- Write specific Cloud Logging queries using the actual structured log fields
- Write specific SQL queries against the actual schema
- Keep procedures to concrete steps — no "consider checking" or "you might want to"

**What to review carefully:**

- SSH commands and file paths — verify these match the actual VM
- `gcloud` commands — run them to confirm they return expected output
- SQL queries — run them against the actual database
- Any recovery procedures — mentally walk through them before committing

The AI will produce a solid 80% draft. The remaining 20% is your job: verifying commands work, adding the specific error messages you've actually seen, and cutting anything that's generic filler rather than specific to *this* system.

---

## 6. Runbook Location and Maintenance

**File path:** `docs/runbook.md`

**Repository structure update:** The runbook sits alongside the four planning documents in `/docs/`. It's referenced from the README under an "Operations" section.

**Maintenance commitment:** The runbook is a living document. When a new failure mode is encountered, add it. When a procedure changes because of a code or infrastructure update, update the runbook in the same PR. Stale runbooks are worse than no runbook — they teach you to distrust the documentation.

Commit convention for runbook updates: `docs: update runbook — [brief description of what changed]`

---

## 7. What the Runbook is NOT Responsible For

To keep scope clear, the runbook does not cover:

- **How to set up the project from scratch** — That's the README and Terraform configs.
- **How the CI/CD pipeline works** — That's `03-cicd-plan.md` and the GitHub Actions workflow files.
- **Architecture decisions or rationale** — That's `01-project-overview.md` and the context document.
- **How to develop locally** — That's the README and `docker-compose.yml`.

The runbook assumes the system is already deployed and running. It answers one question: "Something is wrong (or needs maintenance) — what do I do?"