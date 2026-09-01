# Infrastructure — Bunkai TMS

> Generated: 2026-07-16
> Source: target repo analysis (`upex-bunkai-tms`), `.agents/project.yaml`, `.context/project-config.md`

---

## 1. Overview Diagram

```mermaid
graph TB
    subgraph "Development"
        DEV["Local Dev<br/>localhost:3000<br/>feature/*"]
    end

    subgraph "CI (None)"
        CI["No CI/CD Pipeline<br/>Manual quality gates only"]
    end

    subgraph "Hosting — Vercel"
        STG["Staging<br/>staging-upexbunkai.vercel.app<br/>Auto-deploy: staging branch"]
        PRD["Production<br/>upexbunkai.vercel.app<br/>Auto-deploy: main branch"]
        PREVIEW["Preview Deploys<br/>Vercel per-PR preview URL"]
    end

    subgraph "Cloud Services"
        SUPABASE["Supabase<br/>PostgreSQL + Auth + Storage"]
        RESEND["Resend<br/>Transactional Email<br/><i>not active in MVP</i>"]
    end

    subgraph "Observability"
        LOGS["Stdout JSON Logs<br/>Activity Log DB Table"]
    end

    DEV --> CI --> STG
    DEV --> CI --> PREVIEW
    STG --> PRD
    STG --> SUPABASE
    STG --> RESEND
    PRD --> SUPABASE
    PRD --> RESEND
    STG --> LOGS
    PRD --> LOGS
```

**Flow**: Developer pushes to `feature/*` → manual quality gates (`bun run repo:check`, `bun run repo:fix`) → merge to `staging` → Vercel auto-deploys to staging → merge `staging` to `main` (fast-forward) → Vercel auto-deploys to production.

---

## 2. CI/CD Configuration

### 2.1 Current State: NONE

No `.github/workflows/` directory exists in either the target repo or this QA repo. All quality checks are run manually:

| Gate | Command | Scope |
|------|---------|-------|
| Lint + Format check | `bun run repo:check` | biome lint + format |
| Auto-fix | `bun run repo:fix` | biome check --write |
| TypeScript typecheck | `bun run typecheck` | TypeScript compiler |
| OpenAPI sync | `bun run api:sync` | Generate API types from spec |
| KATA manifest | `bun run kata:manifest` | Regenerate component + ATC registry |
| Manifest validation | `bun run kata:manifest:check` | Pre-commit stale-manifest gate |

**Pre-commit hooks**: Husky + lint-staged configured. `kata:manifest:check` runs on pre-commit. No test execution in hooks.

### 2.2 Recommended CI/CD Setup (Discovery Gap)

Recommended GitHub Actions workflows to add:

| Workflow | Trigger | Jobs |
|----------|---------|------|
| `ci.yml` | PR to `staging`, `main` | lint, typecheck, unit tests, E2E tests |
| `deploy-staging.yml` | Push to `staging` | Vercel deploy (via Vercel GitHub integration) |
| `deploy-production.yml` | Push to `main` | Vercel deploy + smoke tests |
| `regression.yml` | Scheduled (nightly) or manual | Full regression suite |
| `preview-cleanup.yml` | PR closed | Delete Vercel preview deployment |

---

## 3. Deployment Configuration

### 3.1 Vercel

- **Framework detection**: Next.js (auto-detected by Vercel from `next.config.ts`)
- **Build command**: `next build` (Vercel default for Next.js)
- **Output directory**: `.next` (Vercel default)
- **Install command**: `bun install` (Vercel auto-detects bun from `bun.lock`)

| Deploy Type | Trigger | Environment | URL |
|-------------|---------|-------------|-----|
| Production | Push to `main` | Production | `https://upexbunkai.vercel.app` |
| Staging | Push to `staging` | Preview/Staging | `https://staging-upexbunkai.vercel.app` |
| Preview | PR opened/updated | Preview | Vercel-generated per-PR URL |

**Rollback**: Vercel instant rollback via Deployments page in Vercel dashboard. Reverts to any previous deployment with one click. No custom rollback strategy documented.

**No `vercel.json` found** in target repo — Vercel uses zero-config defaults for Next.js projects.

### 3.2 Branch Strategy (main-integration)

```
feature/* ──PR──> staging ──fast-forward──> main
                        │                      │
                        ▼                      ▼
                   Vercel Staging        Vercel Production
```

- `staging` is the integration branch. All work merges here first for pre-production validation.
- `main` receives fast-forward from `staging` after staging validation passes.
- No force-pushes to shared branches. No rebase on pushed commits.

---

## 4. Environments Matrix

| Environment | URL | Branch | Auto Deploy | Approval Required | DB | Auth | Email |
|-------------|-----|--------|-------------|-------------------|-----|------|-------|
| Local | `http://localhost:3000` | `feature/*` | N/A | N/A | Local Supabase (Docker) or shared Supabase project | Supabase GoTrue (local or shared) | Mocked |
| Preview | Vercel per-PR URL | PR branch | Yes (Vercel) | No | Shared Supabase (staging project) | Supabase GoTrue | Resend (test mode) |
| Staging | `https://staging-upexbunkai.vercel.app` | `staging` | Yes (Vercel) | Manual (merge to staging) | Shared Supabase (staging project) | Supabase GoTrue | Resend (test mode) |
| Production | `https://upexbunkai.vercel.app` | `main` | Yes (Vercel) | Manual (merge to main) | Supabase (production project) | Supabase GoTrue | Resend (live) |

**Notes**:
- Staging and Production use separate Supabase projects (or at minimum separate schemas/roles).
- Preview environments share the staging Supabase backend.
- Resend is configured but not actively sending in MVP. When enabled, staging/Preview should use Resend test mode API key.

---

## 5. Environment Variables by Environment

### 5.1 Local

| Variable | Purpose | Source |
|----------|---------|--------|
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase project URL | `.env.local` |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase anon (public) key | `.env.local` |
| `SUPABASE_SERVICE_ROLE_KEY` | Supabase service_role key (server-only) | `.env.local` |
| `NEXT_PUBLIC_SITE_URL` | Canonical site URL (for auth redirects) | `.env.local` — `http://localhost:3000` |
| `RESEND_API_KEY` | Resend API key (not active in MVP) | `.env.local` |
| `OPENAI_API_KEY` | OpenAI API key (AI features) | `.env.local` |

### 5.2 Staging

| Variable | Purpose | Source |
|----------|---------|--------|
| `NEXT_PUBLIC_SUPABASE_URL` | Staging Supabase project URL | Vercel env vars |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Staging Supabase anon key | Vercel env vars |
| `SUPABASE_SERVICE_ROLE_KEY` | Staging Supabase service_role key | Vercel env vars |
| `NEXT_PUBLIC_SITE_URL` | Canonical site URL | Vercel env vars — `https://staging-upexbunkai.vercel.app` |
| `RESEND_API_KEY` | Resend test-mode API key | Vercel env vars |
| `OPENAI_API_KEY` | OpenAI API key | Vercel env vars |

### 5.3 Production

| Variable | Purpose | Source |
|----------|---------|--------|
| `NEXT_PUBLIC_SUPABASE_URL` | Production Supabase project URL | Vercel env vars |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Production Supabase anon key | Vercel env vars |
| `SUPABASE_SERVICE_ROLE_KEY` | Production Supabase service_role key | Vercel env vars |
| `NEXT_PUBLIC_SITE_URL` | Canonical site URL | Vercel env vars — `https://upexbunkai.vercel.app` |
| `RESEND_API_KEY` | Resend production API key | Vercel env vars |
| `OPENAI_API_KEY` | OpenAI API key | Vercel env vars |

---

## 6. Secrets Management

| Secret Type | Storage | Rotation | Access Control | Notes |
|-------------|---------|----------|----------------|-------|
| Supabase anon key | Vercel env vars (prod/staging), `.env.local` (local) | Manual (Supabase dashboard) | Public — exposed to browser | `NEXT_PUBLIC_` prefix makes it available client-side |
| Supabase service_role key | Vercel env vars (prod/staging), `.env.local` (local) | Manual (Supabase dashboard) | Server-only — never exposed to client | Used for admin operations, activity log writes |
| Resend API key | Vercel env vars (prod/staging), `.env.local` (local) | Manual (Resend dashboard) | Server-only | Separate keys for test mode vs production |
| OpenAI API key | Vercel env vars (prod/staging), `.env.local` (local) | Manual (OpenAI dashboard) | Server-only | Used for AI features |
| DB credentials (full) | Supabase dashboard | Managed by Supabase | Supabase project owner | Not exposed in `.env` — managed through Supabase connection pooling |
| PAT hashes (in-app) | `personal_access_tokens_secrets` DB table | N/A (hashed) | No grants for `qa_inspector_*` roles | Migration 0011 isolates token secrets from non-admin roles |
| Magic link tokens (in-app) | `magic_link_secrets` DB table | N/A (hashed) | No grants for `qa_inspector_*` roles | Migration 0011 isolates token secrets from non-admin roles |

**Secret isolation architecture** (from migration 0011): Sensitive columns (token hashes) are stored in sibling secret tables with restricted grants. The main tables hold non-sensitive metadata. QA roles (`qa_inspector_ro`, `qa_inspector_rw`) have no SELECT access to secret tables.

---

## 7. Cloud Services

| Service | Tier | Purpose | Configuration | Status |
|---------|------|---------|---------------|--------|
| **Vercel** | Hobby/Pro (TBD) | Hosting, serverless execution, CDN | `next.config.ts` for framework detection; no `vercel.json` | Active |
| **Supabase** | Free/Pro (TBD) | PostgreSQL database, GoTrue auth, Storage, Realtime | `NEXT_PUBLIC_SUPABASE_URL` + `SUPABASE_SERVICE_ROLE_KEY` | Active |
| **Resend** | Free (TBD) | Transactional email (magic links, invites, notifications) | `RESEND_API_KEY` configured; not sending in MVP | Configured, not active |
| **GitHub** | Free/Team | Source control, PRs | Repository: `upex-bunkai-tms` | Active |

**No additional cloud services** (no Sentry, DataDog, Cloudflare, AWS, GCP, Azure).

---

## 8. Database Infrastructure

### 8.1 Supabase PostgreSQL

| Attribute | Detail |
|-----------|--------|
| Provider | Supabase |
| Engine | PostgreSQL (version managed by Supabase) |
| Client library | `@supabase/supabase-js` (TypeScript SDK) |
| ORM | None — direct PostgREST + Supabase JS client |
| Connection pooling | Supabase PgBouncer (via Supabase connection string) |
| Migrations | `supabase/migrations/` (0011 latest) |
| Schema versioning | Sequential migration files (`0001_...sql` through `0011_...sql`) |

### 8.2 Schema Overview

- **20 tables** across the application schema
- **Row-Level Security (RLS)** enabled on all user-facing tables
- **Multi-tenancy**: `workspace_id` column on all resources; RLS policies scope access to `auth.uid()` workspace membership
- **RBAC**: `workspace_member.role` enum (`owner`, `admin`, `member`, `viewer`) drives authorization
- **Secret isolation** (migration 0011): `personal_access_tokens_secrets`, `magic_link_secrets` — no grants for QA roles
- **Audit trail**: `activity_log` table — writes via `service_role` bypassing RLS; reads via RLS scoped to workspace

### 8.3 Database Roles

| Role | Purpose | Access Level |
|------|---------|--------------|
| `authenticated` | End-user requests via Supabase JS client | RLS-enforced per-workspace |
| `anon` | Unauthenticated public access | Minimal (login, signup) |
| `service_role` | Server-side operations (bypasses RLS) | Full access — used only in API routes behind `withApiHandler` |
| `qa_inspector_ro` | QA read-only database inspection | Read-only on non-secret tables; **no access to secret tables** |
| `qa_inspector_rw` | QA read-write database inspection (seed data, cleanup) | Read-write on non-secret tables; **no access to secret tables** |

### 8.4 Backups

- **Managed by Supabase**: Project-level automated backups. Frequency and retention depend on Supabase plan tier.
- **No custom backup scripts** in the repository.
- **Point-in-time recovery**: Available on Supabase Pro plan and above.

---

## 9. Infrastructure Resources Diagram

```mermaid
graph TB
    subgraph "Vercel (Hosting)"
        NEXT["Next.js 15 Server<br/>App Router"]
        API["API Routes<br/>withApiHandler + Zod"]
        STATIC["Static Assets<br/>Vercel CDN"]
    end

    subgraph "Supabase (Backend)"
        PG[("PostgreSQL<br/>20 tables + RLS")]
        AUTH["GoTrue Auth<br/>Magic Links + OAuth"]
        STORAGE["Supabase Storage<br/>File uploads"]
        REALTIME["Supabase Realtime<br/>WebSocket subscriptions"]
    end

    subgraph "Resend (Email)"
        EMAIL["Transactional Email<br/>Magic links + Invites<br/><i>not active in MVP</i>"]
    end

    subgraph "DNS"
        VERCEL_DNS["upexbunkai.vercel.app<br/>staging-upexbunkai.vercel.app<br/>Vercel-provided domains"]
    end

    NEXT --> PG
    NEXT --> AUTH
    NEXT --> STORAGE
    NEXT --> REALTIME
    NEXT -.-> EMAIL
    VERCEL_DNS --> NEXT
```

**Key**: Solid arrows = active runtime connections. Dotted arrows = configured but not active in MVP.

---

## 10. Infrastructure as Code

**Current state: NONE.**

| Tool | Present? | Notes |
|------|----------|-------|
| Terraform | No | No `.tf` files |
| Pulumi | No | No `Pulumi.yaml` |
| AWS CDK | No | No CDK app |
| SST (Serverless Stack) | No | No `sst.config.ts` |
| Ansible | No | No playbooks |
| Docker Compose (production) | No | Only local Supabase CLI uses Docker |
| Kubernetes manifests | No | No K8s config |
| Vercel CLI config | No | No `vercel.json` — zero-config default |

**Discovery Gap**: Infrastructure is provisioned manually via Supabase dashboard and Vercel dashboard. No reproducible infrastructure definition exists. If the project grows, consider Terraform for Supabase + Vercel, or at minimum a `vercel.json` with explicit configuration.

---

## 11. Monitoring & Observability

### 11.1 What Exists

| Component | Implementation | Details |
|-----------|----------------|---------|
| Structured logging | `lib/api/logging.ts` | JSON-formatted logs to stdout. Captured by Vercel log drains. |
| Request tracing | `lib/api/request-id.ts` | `x-request-id` header generated per-request, propagated across internal calls. |
| Audit trail | `activity_log` DB table | Writes via `service_role`. Records: actor, action, resource, workspace, timestamp. Queryable via Supabase dashboard. |
| Vercel logs | Vercel Dashboard | Runtime logs, build logs, function metrics (invocations, duration, errors). |
| Supabase logs | Supabase Dashboard | Query logs, auth events, storage operations. |

### 11.2 Gaps (Discovery)

| Gap | Impact | Recommendation |
|-----|--------|----------------|
| No error tracking (Sentry, etc.) | Production errors are invisible unless someone checks Vercel logs | Add Sentry or equivalent for error aggregation + alerting |
| No uptime monitoring | No alert if staging or production goes down | Add Vercel Analytics or external uptime monitor (e.g., Better Uptime, Pingdom) |
| No performance monitoring (APM) | No visibility into slow API routes, DB query latency, or frontend performance | Add Vercel Analytics (Web Vitals) + Supabase query performance dashboard |
| No alerting | No notifications for errors, downtime, or anomalies | Wire Sentry/Vercel to Slack or email alerts |
| No metrics/ dashboard | No central view of system health | Aggregate Vercel + Supabase metrics into a dashboard (Grafana or Vercel Analytics) |
| No log aggregation | Logs are siloed: Vercel stdout + Supabase DB logs, not unified | Consider log drain to a central service (Datadog, Logtail, etc.) |

### 11.3 QA-Relevant Observability

| Need | Current State | Gap |
|------|---------------|-----|
| Test result logging | Not applicable (no CI) | CI pipeline should output structured test results |
| E2E trace correlation | Not applicable | Playwright traces + `x-request-id` correlation |
| DB state inspection | `qa_inspector_ro` role + Supabase dashboard | Add DB snapshot/restore for test isolation |
| Flaky test detection | Not applicable (no tests) | Allure history + trend analysis needed |

---

## 12. Deployment Checklist

### 12.1 Pre-Deploy (Recommended)

- [ ] `bun run repo:check` — lint + format check passes
- [ ] `bun run typecheck` — TypeScript compilation clean
- [ ] `bun run kata:manifest:check` — manifest up to date
- [ ] All tests pass (E2E, API, integration)
- [ ] Supabase migrations applied to target environment
- [ ] Environment variables verified in Vercel dashboard for target environment
- [ ] No secrets in code or commit messages
- [ ] CHANGELOG updated (if applicable)

### 12.2 Post-Deploy (Recommended)

- [ ] Smoke test critical flows (login, workspace creation, ATC CRUD) on deployed URL
- [ ] Verify Supabase connection (REST API health check)
- [ ] Check Vercel function logs for startup errors
- [ ] Verify RLS policies working (attempt unauthorized access)
- [ ] Monitor for 5–10 minutes for error spikes
- [ ] Verify `x-request-id` propagation in response headers

### 12.3 Rollback (Recommended)

- [ ] Identify failing deployment in Vercel dashboard
- [ ] Click "Promote" on the last known-good deployment (instant rollback)
- [ ] Verify rollback with smoke test
- [ ] If DB migration was part of the failed deploy, assess whether rollback migration is needed
- [ ] File post-mortem issue with root cause and fix plan
- [ ] Notify team in Slack/Jira

---

## 13. Discovery Gaps

| # | Gap | Severity | Action |
|---|-----|----------|--------|
| 1 | No CI/CD pipeline configured | HIGH | Create `.github/workflows/` with lint, typecheck, test on PR |
| 2 | No `vercel.json` — zero-config only | LOW | Document implicit Vercel behavior; add explicit `vercel.json` if custom config needed |
| 3 | Infrastructure provisioned manually | MEDIUM | No IaC. Consider Terraform or `vercel.json` + Supabase CLI for reproducible environments |
| 4 | Supabase plan tier unknown | LOW | Confirm Free vs Pro — affects backup frequency, PITR availability, and connection pool limits |
| 5 | Vercel plan tier unknown | LOW | Confirm Hobby vs Pro — affects function timeout, concurrency, and analytics availability |
| 6 | Custom domain unknown | LOW | Only `*.vercel.app` domains observed. Confirm if custom domain is planned |
| 7 | Separate Supabase projects for staging vs prod unknown | MEDIUM | Staging should use a dedicated Supabase project to avoid data contamination |
| 8 | Email delivery not tested end-to-end | LOW | Resend configured but not active. When enabled, verify staging uses test-mode API key |
| 9 | DB backup restoration never tested | MEDIUM | Supabase provides automated backups — restoration procedure should be documented and tested |
| 10 | Vercel environment variable parity not verified | MEDIUM | Staging and Production Vercel env vars should be audited for parity (excluding secrets) |

---

## 14. QA Relevance

### 14.1 CI Integration for Test Jobs

Since no CI pipeline exists, the following must be built to enable automated QA:

- **PR checks**: Run lint + typecheck + unit tests + E2E smoke tests on every PR to `staging` and `main`.
- **Regression pipeline**: Scheduled or manually triggered full regression suite against staging.
- **Allure report publishing**: GitHub Actions should build + publish Allure reports as artifacts or GitHub Pages.
- **Playwright trace storage**: Attach Playwright traces to test artifacts for failure debugging.

### 14.2 Test Environment Access

| Concern | Status | Action |
|---------|--------|--------|
| Staging URL reachable | `https://staging-upexbunkai.vercel.app` confirmed in config | Smoke test before running full suite |
| QA database role access | `qa_inspector_ro` and `qa_inspector_rw` roles exist in schema | Verify grants active in Supabase dashboard |
| Test user credentials | Need explicit test accounts per role (`owner`, `admin`, `member`, `viewer`) | Create + seed test users with known credentials |
| Email testing | Resend not active; magic links returned in API response | Can test magic-link flow by extracting link from API response. When Resend goes live, use Resend test mode or mailpit |
| Staging data isolation | Unknown if staging uses separate Supabase project | Confirm — E2E tests will create/delete data and must not pollute production |

### 14.3 DB Seeding for E2E Tests

| Need | Recommendation |
|------|----------------|
| Test workspace | Seed a known workspace with all roles populated (`owner`, `admin`, `member`, `viewer`) |
| Test data | Seed ATCs, checklists, templates for deterministic E2E assertions |
| Cleanup strategy | `qa_inspector_rw` role for test data cleanup. Alternative: database template or `pg_dump` snapshot restore |
| Secret table verification | Assert that `qa_inspector_*` roles return empty from `personal_access_tokens_secrets` and `magic_link_secrets` |

### 14.4 Recommended Test Environment Architecture

```mermaid
graph TB
    subgraph "CI Runner (GitHub Actions)"
        PW["Playwright<br/>E2E + API Tests"]
        ALLURE["Allure Reporter"]
    end

    subgraph "Staging"
        STG_APP["Vercel Staging<br/>staging-upexbunkai.vercel.app"]
        STG_DB[("Supabase Staging<br/>Seeded test data")]
    end

    subgraph "QA Tooling"
        DBHUB["DBHub MCP<br/>qa_inspector_ro<br/>DB validation"]
        OPENAPI["OpenAPI MCP<br/>Contract testing"]
    end

    PW --> STG_APP
    PW --> STG_DB
    PW --> ALLURE
    DBHUB --> STG_DB
    OPENAPI --> STG_APP
```

---

## Appendix A: File References

| File | Purpose |
|------|---------|
| `next.config.ts` | Vercel framework detection, redirects, headers |
| `supabase/migrations/0011_*.sql` | Latest migration — secret isolation pattern |
| `lib/api/logging.ts` | Structured JSON logging |
| `lib/api/request-id.ts` | Request ID generation and propagation |
| `.env.example` | Template for required environment variables |
| `.context/project-config.md` | Project configuration (tech stack, environments, access) |
| `.context/risk-assessment.md` | Risk assessment (CI/CD, secrets, email gaps) |

---

## Appendix B: Key Commands

```bash
# Quality gates (manual)
bun run repo:check          # biome lint + format check
bun run repo:fix            # biome auto-fix
bun run typecheck           # TypeScript compiler check
bun run api:sync            # Generate TypeScript types from OpenAPI spec
bun run kata:manifest       # Regenerate component + ATC registry
bun run kata:manifest:check # Validate manifest is up to date (pre-commit hook)

# Database
bun run supabase:migrate    # Apply migrations to local Supabase
bun run supabase:seed       # Seed local database (if configured)
```
