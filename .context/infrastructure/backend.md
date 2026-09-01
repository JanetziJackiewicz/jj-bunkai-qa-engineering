# Backend Infrastructure — Bunkai TMS

> Source code: `D:\upex\projects\bunkai\upex-bunkai-tms`
> Document generated: 2026-07-16

Target application backend. Next.js 15 App Router API routes backed by Supabase PostgreSQL, consumed by the QA test framework in this repo.

---

## 1. Runtime Environment

| Property | Value |
|---|---|
| Language | TypeScript 5.9.3 |
| Runtime / package manager | Bun |
| Framework | Next.js 15 (App Router) |
| Build target | ES2022 |
| Module system | ESNext, bundler resolution |
| Strict mode | `strict: true` (tsconfig.json) |
| JSX | `preserve` (Next handles compilation) |
| React version | 19 |
| Linting | ESLint (`@antfu/eslint-config`) |
| Formatting | Prettier |
| Pre-commit | Husky + lint-staged |
| Single-source env validation | `lib/env.ts` (Zod schema, `server-only`) |

---

## 2. Package Scripts

| Script | Command | Purpose |
|---|---|---|
| `dev` | `next dev` | Local dev server (HMR, fast refresh) |
| `build` | `next build` | Production build |
| `start` | `next start` | Start production server |
| `typecheck` | `tsc --noEmit` | Type-check entire project |
| `setup` | `bun cli/doctor.ts --preflight && bun cli/install.ts` | First-time project initialization |
| `setup:doctor` | `bun cli/doctor.ts` | Preflight checks only |
| `agents:setup` | `bun scripts/agents-setup.ts` | AI agent tooling configuration |
| `up` | `bun cli/update-boilerplate.ts` | Update boilerplate from upstream |
| `api:sync` | `bun scripts/sync-openapi.ts` | Sync OpenAPI schemas to `api/schemas/` |
| `openapi:gen` | `bun scripts/openapi-gen.ts` | Generate `public/openapi.json` |
| `openapi:diff` | `bun scripts/openapi-diff.ts` | Diff OpenAPI spec against last known |
| `vars:check` | `bun scripts/lint-vars.ts` | Validate `{{VAR}}` syntax in `.md` / `.yaml` |
| `skills:check` | `bun scripts/lint-skills.ts` | Validate skill references |
| `skills:registry` | `bun scripts/build-skill-registry.ts` | Build skill registry document |
| `skills:registry:check` | `bun scripts/build-skill-registry.ts --check` | Validate skill registry (CI gate) |
| `jira:sync-fields` | `bun scripts/sync-jira-fields.ts` | Sync Jira custom fields to `.agents/` |
| `jira:sync-workflows` | `bun scripts/sync-jira-workflows.ts` | Sync Jira workflows to `.agents/` |
| `jira:sync-issues` | `bun scripts/sync-jira-issues.ts` | Sync Jira issues to `.context/PBI/` |
| `jira:sync-link-types` | `bun scripts/sync-jira-link-types.ts` | Sync Jira link types |
| `jira:check` | `bun scripts/check-jira-setup.ts` | Validate Jira integration setup |
| `format:fix` | `prettier --write "**/*.{json,yml,yaml,css,scss,html}"` | Auto-format non-TS assets |
| `format:check` | `prettier --check "**/*.{json,yml,yaml,css,scss,html}"` | Check formatting (CI gate) |
| `lint:check` | `eslint .` | Lint all files |
| `lint:fix` | `eslint --fix .` | Auto-fix lint violations |
| `types:check` | `tsc --noEmit` | Type-check (alias of `typecheck`) |
| `types:gen` | `bun scripts/gen-supabase-types.ts` | Generate `lib/types/supabase.ts` from DB schema |
| `repo:check` | format + lint + types + vars + env + skills | Full repo quality gate (CI) |
| `repo:fix` | same as check but auto-fix | Full repo quality auto-fix |
| `clean` | `rm -rf node_modules dist .next` | Clean build artifacts |
| `prepare` | `husky` | Install Git hooks |
| `claude` | `bash -c "set -a; . ./.env; set +a; exec claude"` | Launch Claude Code with .env loaded |
| `opencode` | `bash -c "set -a; . ./.env; set +a; exec opencode"` | Launch OpenCode with .env loaded |
| `vars:env:check` | `bun scripts/check-vars.ts` | Validate .env against schema |

---

## 3. Core Dependencies

### Runtime

| Category | Package | Version | Purpose |
|---|---|---|---|
| Framework | `next` | ^15 | App Router, API routes, SSR |
| UI | `react`, `react-dom` | ^19 | React runtime |
| DB client | `@supabase/ssr` | ^0.10.3 | Server-side Supabase with cookie session |
| DB client | `@supabase/supabase-js` | ^2.106.0 | Vanilla Supabase JS client (admin) |
| Validation | `zod` | ^4.4.3 | Runtime schema validation |
| OpenAPI | `@asteasolutions/zod-to-openapi` | ^8.5.0 | Generate OpenAPI 3.1 from Zod schemas |
| OpenAPI UI | `@scalar/api-reference-react` | ^0.9.38 | Scalar UI at `/api/docs` |
| Table | `@tanstack/react-table` | ^8.21.3 | Headless table component |
| Code editor | `@monaco-editor/react` | ^4.7.0 | Monaco editor for ATC body |
| UI | `@radix-ui/react-dialog` | ^1.1.15 | Accessible dialog |
| UI | `@radix-ui/react-dropdown-menu` | ^2.1.16 | Accessible dropdown menu |
| UI | `@radix-ui/react-tabs` | ^1.1.13 | Accessible tabs |
| UI | `@radix-ui/react-tooltip` | ^1.2.8 | Accessible tooltip |
| Icons | `lucide-react` | ^1.16.0 | Icon library |
| Styling | `tailwind-merge` | ^3.6.0 | Tailwind class merging |
| Styling | `clsx` | ^2.1.1 | Conditional class names |
| Styling | `class-variance-authority` | ^0.7.1 | CVA for component variants |
| Toasts | `sonner` | ^2.0.7 | Toast notifications |
| Command palette | `cmdk` | ^1.1.1 | Command palette UI |
| CLI | `@clack/prompts` | ^1.4.0 | Interactive CLI prompts |
| CLI | `@inquirer/prompts` | ^8.1.0 | Interactive CLI prompts (alt) |
| Terminal | `boxen` | ^8.0.1 | CLI box decorations |
| Terminal | `cli-table3` | ^0.6.5 | CLI table output |
| Terminal | `figures` | ^6.1.0 | Unicode symbols |
| Terminal | `picocolors` | ^1.1.1 | Terminal colors |
| YAML | `yaml` | ^2.8.2 | YAML parsing/generation |

### Dev

| Category | Package | Version | Purpose |
|---|---|---|---|
| ESLint | `@antfu/eslint-config` | ^4.16.0 | Shared ESLint config |
| ESLint | `@next/eslint-plugin-next` | ^16.2.6 | Next.js ESLint rules |
| Types | `@types/bun` | ^1.3.5 | Bun type definitions |
| Types | `@types/node` | ^25.0.3 | Node.js type definitions |
| Types | `@types/react` | ^19.0.0 | React type definitions |
| Types | `@types/react-dom` | ^19.0.0 | React DOM type definitions |
| PostCSS | `autoprefixer` | ^10.5.0 | CSS vendor prefixes |
| PostCSS | `postcss` | ^8.5.15 | PostCSS processor |
| Tailwind | `tailwindcss` | ^3.4 | Utility-first CSS framework |
| Env | `dotenv-cli` | ^8.0.0 | Load `.env` before CLI commands |
| Lint | `eslint` | ^9.28.0 | Linter |
| Format | `prettier` | ^3.7.4 | Formatter |
| Language | `typescript` | ^5.9.3 | TypeScript compiler |
| Git hooks | `husky` | ^9.1.7 | Pre-commit hook runner |
| Staged | `lint-staged` | ^16.2.7 | Run linters on staged files only |

---

## 4. Environment Variables

### Required (validated by `lib/env.ts`)

| Variable | Purpose | Notes |
|---|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase project URL | Format: `https://<ref>.supabase.co` |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase anon key | Browser-safe; unauthenticated + authenticated requests |
| `SUPABASE_SERVICE_ROLE_KEY` | Supabase service_role key | Server-only; bypasses RLS; admin client |
| `NEXT_PUBLIC_APP_URL` | App base URL | Default: `http://localhost:3000` |

### Optional — Core

| Variable | Purpose | Notes |
|---|---|---|
| `SUPABASE_JWT_SECRET` | JWT signing secret | For custom claims; optional in MVP |
| `RESEND_API_KEY` | Resend email API | Not active in MVP |

### External Service Integrations

| Variable | Service | Purpose |
|---|---|---|
| `ATLASSIAN_URL` | Jira Cloud | Instance URL (`https://<name>.atlassian.net`) |
| `ATLASSIAN_EMAIL` | Jira Cloud | Account email for API token auth |
| `ATLASSIAN_API_TOKEN` | Jira Cloud | API token |
| `TAVILY_API_KEY` | Tavily | Web search MCP |
| `SUPABASE_ACCESS_TOKEN` | Supabase Mgmt API | Personal access token for Supabase MCP |
| `N8N_API_URL` | n8n | Workflow automation URL |
| `N8N_API_KEY` | n8n | Workflow automation API key |

### Direct Database (Postgres)

| Variable | Purpose |
|---|---|
| `POSTGRES_HOST` | DB host (`db.<ref>.supabase.co`) |
| `POSTGRES_USER` | DB user (default: `postgres`) |
| `POSTGRES_PASSWORD` | DB password |
| `POSTGRES_DATABASE` | DB name (default: `postgres`) |
| `POSTGRES_URL` | Pooled connection (port 6543) |
| `POSTGRES_URL_NON_POOLING` | Direct connection (port 5432) |
| `POSTGRES_PRISMA_URL` | Pooled + pgbouncer (Prisma compat) |

### Variable Resolution Notes

- `NEXT_PUBLIC_*` variables are exposed to the browser **only** when accessed via static `process.env.VAR_NAME`. Next.js inlines them at build time. Dynamic bracket access (`process.env["NEXT_PUBLIC_X"]`) resolves to `undefined` in the browser.
- `SUPABASE_SERVICE_ROLE_KEY` is server-only (imports `server-only`). Must never reach the browser bundle.
- Launcher scripts (`bun run claude`, `bun run opencode`) wrap the binary with `dotenv-cli` to inject `.env` vars.
- `.env.example` documents new-style keys (`SUPABASE_PUBLISHABLE_KEY`, `SUPABASE_SECRET_KEY`) as aliases for `NEXT_PUBLIC_SUPABASE_ANON_KEY` / `SUPABASE_SERVICE_ROLE_KEY`.

---

## 5. Database Configuration

| Property | Value |
|---|---|
| Provider | Supabase (managed PostgreSQL) |
| ORM | None — direct Supabase JS client + PostgREST |
| Schema | `public` |
| Types | Auto-generated: `bun run types:gen` → `lib/types/supabase.ts` (~912 lines) |
| Connection modes | Pooled (port 6543, PgBouncer), Direct (port 5432) |
| RLS | Row-Level Security enabled on **every** table |
| Secret isolation | Sensitive hashes in sibling `*_secrets` tables; QA roles (`qa_inspector_ro`, `qa_inspector_rw`) have `REVOKE ALL` on secret tables — only `service_role` can read them (migration 0011) |

### Client Variants

| Client | File | Key | Purpose |
|---|---|---|---|
| Browser | `lib/supabase/client.ts` | `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Client-side calls (per-tab singleton) |
| Server | `lib/supabase/server.ts` | `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Server Components, Route Handlers, cookie session |
| Admin | `lib/supabase/admin.ts` | `SUPABASE_SERVICE_ROLE_KEY` | Bypasses RLS; PAT verify/mint, idempotency, bootstrap |

### Database Schema Overview

20 tables across 12 migrations:

| Migration | Topic | Key Tables / Objects |
|---|---|---|
| 0001 | Tenancy | `workspaces`, `workspace_members` |
| 0002 | Projects & Modules | `projects`, `modules` |
| 0003 | Authoring | Authoring session tables |
| 0004 | ATCs | `atcs` |
| 0005 | RLS Helpers | RPC: `bunkai_is_workspace_member`, etc. |
| 0006 | Bootstrap | RPC: `bunkai_bootstrap_workspace` |
| 0007 | Save ATC | RPC: `bunkai_save_atc` |
| 0008 | Access Tokens | `access_tokens`, `magic_link_tokens` |
| 0009 | Cross-Cutting | `idempotency_keys` |
| 0010 | Workspace Invites | `workspace_invites` |
| 0011 | Secret Isolation | `access_token_secrets`, `magic_link_token_secrets`, `workspace_invite_secrets` |
| 0012 | Legacy Cleanup | Drops legacy hash columns (moved to sibling tables in 0011) |

---

## 6. Migration Commands

```bash
# Push migrations to remote Supabase project
supabase db push

# Generate a new migration from local diff
supabase db diff -f <migration_name>

# Reset local DB to match migrations
supabase db reset

# Generate TypeScript types from remote DB schema
bun run types:gen
```

Migration files live in `supabase/migrations/` as numbered SQL files (`0001_tenancy.sql` through `0012_drop_legacy_token_hashes.sql`). Latest migration: **0012**.

---

## 7. Build Configuration

| Config file | Key options |
|---|---|
| `next.config.ts` | `reactStrictMode: true`, `typedRoutes: true`, `outputFileTracingRoot: __dirname` |
| `tsconfig.json` | Target ES2022, Module ESNext, bundler resolution, `strict: true`, `noEmit: true` |
| Path aliases | `@/*` → `./*`, `@app/*` → `./app/*`, `@components/*` → `./components/*`, `@lib/*` → `./lib/*` |
| CSS | Tailwind CSS 3 + PostCSS + autoprefixer |
| Lint config | `@antfu/eslint-config` (flat config) |

---

## 8. Local Development Setup

```bash
# Clone the target repo
git clone <target-repo-url> && cd upex-bunkai-tms

# Copy and fill environment variables
cp .env.example .env
# Fill in:
#   NEXT_PUBLIC_SUPABASE_URL
#   NEXT_PUBLIC_SUPABASE_ANON_KEY
#   SUPABASE_SERVICE_ROLE_KEY
#   NEXT_PUBLIC_APP_URL

# Install dependencies
bun install

# First-time setup (doctor + installer)
bun run setup

# Generate DB types (requires reachable Supabase project)
bun run types:gen

# Generate OpenAPI spec
bun run openapi:gen

# Start dev server (http://localhost:3000)
bun run dev

# Full quality gate
bun run repo:check
```

---

## 9. API Endpoints

### Health Check

```
GET /api/v1/health
```

Response (200):
```json
{
  "ok": true,
  "service": "bunkai-tms",
  "env": "local",
  "ts": "2026-07-16T00:00:00.000Z"
}
```

- Dynamic route (`force-dynamic`), never cached.
- Wrapped in `withApiHandler()` — gets `x-request-id`, structured JSON access log on stdout.
- No auth required.

### API v1 Route Table

| Route | Methods | Auth | Description |
|---|---|---|---|
| `/api/v1/health` | GET | None | Liveness probe |
| `/api/v1/auth/magic-link` | POST | None | Send magic link email |
| `/api/v1/auth/signin` | POST | None | Password sign-in (returns PAT) |
| `/api/v1/auth/signup` | POST | None | Sign-up + workspace bootstrap |
| `/api/v1/tokens` | GET, POST | Cookie / Bearer | List / mint PATs |
| `/api/v1/tokens/[id]` | DELETE | Cookie / Bearer | Revoke a PAT |
| `/api/v1/me` | GET | Cookie / Bearer | Current user profile |
| `/api/v1/me/active-workspace` | PUT | Cookie / Bearer | Set active workspace |
| `/api/v1/workspaces` | GET, POST | Cookie / Bearer | List / create workspaces |
| `/api/v1/workspaces/[id]` | GET, PATCH, DELETE | Cookie / Bearer | Workspace CRUD |
| `/api/v1/workspaces/[id]/invites` | GET, POST | Cookie / Bearer | List / create invites |
| `/api/v1/workspaces/[id]/invites/[inviteId]` | DELETE | Cookie / Bearer | Revoke invite |
| `/api/v1/invites/accept` | POST | Cookie / Bearer | Accept workspace invite |

Each route has a sibling `route.openapi.ts` file that registers endpoint schemas with `lib/openapi/registry.ts` at module load. The OpenAPI spec is built via `bun run openapi:gen` → `public/openapi.json`.

### OpenAPI Documentation

```
GET /api/openapi    → public/openapi.json (static, 5-min cache)
GET /api/docs       → Scalar UI (interactive API reference)
```

### API Handler Pattern

All v1 routes wrap in `withApiHandler()` from `lib/api/handler.ts`:

| Feature | Implementation |
|---|---|
| Request ID | `x-request-id` header — inbound or minted UUID |
| Logging | Single-line JSON to stdout: level, ts, component, request_id, method, path, status, duration_ms |
| Error mapping | `ApiError` → error envelope with code + message + details + request_id |
| Zod errors | Caught → `validation_failed` (422), `details: ZodError.issues` |
| Unknown errors | Mapped to `internal_error` (500) |

### Error Envelope

```json
{
  "error": {
    "code": "validation_failed",
    "message": "Request body failed validation.",
    "details": [],
    "request_id": "uuid"
  }
}
```

Error codes: `bad_request`, `validation_failed`, `unauthorized`, `forbidden`, `not_found`, `method_not_allowed`, `conflict`, `idempotency_key_required`, `idempotency_key_invalid`, `rate_limited`, `internal_error`, `upstream_error`.

---

## 10. Authentication Architecture

### Dual-Mode Auth (`lib/api/auth.ts`)

```
Request with "Authorization: Bearer bk_pat_*"  →  requireBearerToken()  →  PAT verification
Request with Supabase session cookie            →  supabase.auth.getUser()  →  cookie session
```

Priority: Bearer token checked first (explicit PAT is never shadowed by a stale cookie).

### Bearer PAT (`lib/api/middleware/bearer.ts`)

- **Format**: `bk_pat_<12-char-prefix>.<base64url-secret>`
- **Storage**: `access_tokens` (metadata: user_id, scopes, expires_at, revoked_at) + `access_token_secrets` (SHA-256 hash)
- **Lookup**: O(1) by `token_prefix` index → iterate candidates → constant-time SHA-256 comparison
- **Checks**: hash match, `revoked_at IS NULL`, `expires_at > now()` (when set)
- **Error handling**: Uniform 401 on ALL failure paths — never leaks which check failed
- **Side effects**: `last_used_at` updated fire-and-forget (never fails the request)
- **Secret hash**: Computed over full secret (prefix + remainder, no dot) — see `lib/api/bearer.ts` comment for the edge case fix

### PAT Scopes (`lib/api/pat.ts`)

| Scope | Description |
|---|---|
| `atc:read` | Read ATCs |
| `atc:write` | Create / update ATCs |
| `run:execute` | Execute test runs |
| `workspace:admin` | Administrative workspace operations |

Cookie sessions are unscoped — RLS is the sole constraint. Bearer-scoped endpoints use `requireScopeOrCookie(ctx, scope)` which passes cookie sessions through but gates Bearer-only requests.

### PAT Minting (`lib/api/pat.ts`)

- Generates 32 random bytes → base64url-encoded
- First 12 chars = `token_prefix` (indexed, O(1) lookup)
- Full secret hashed with SHA-256 → stored in `access_token_secrets` (service_role only)
- Returned token: `bk_pat_<prefix>.<remainder>` (dot is visual separator only)
- Expiry: optional `expiresInDays` → `expires_at` column (null = never)

### Idempotency (`lib/api/idempotency.ts`)

- **Header**: `Idempotency-Key: <8-128 chars, [a-zA-Z0-9_-]>`
- **Table**: `idempotency_keys` (migration 0009)
- **Lifecycle**: `pending` → `succeeded` (stores response snapshot) / `failed` (key reusable)
- **Replay detection**: same key + different payload → 409 Conflict
- **Replay success**: same key + same payload + succeeded → returns stored snapshot
- **TTL**: 24h (inferred from Vercel function max duration; no explicit cleanup yet)
- Uses admin client throughout (bypasses RLS for idempotency writes)

### Middleware (`middleware.ts`)

```
ALL requests (except _next/static, _next/image, favicon.ico, static files)
  -> createServerClient -> supabase.auth.getUser()
  -> Protected (/projects, /onboarding): no user -> redirect to /login?next=<path>
  -> Public (/login, /auth, /api/auth): pass through
  -> Session refresh: rotated cookies written to both request + response
```

Matcher: `/((?!_next/static|_next/image|favicon.ico|.*\\..*).*)`

---

## 11. App Routing — Access Matrix

| Path | Access | Notes |
|---|---|---|
| `/login` | Public | Redirect target for unauthenticated |
| `/auth/*` | Public | OAuth / magic link callbacks |
| `/api/auth/*` | Public | Auth API internals |
| `/projects`, `/projects/*` | Protected | Redirects to `/login?next=<path>` |
| `/onboarding` | Protected | Redirects to `/login?next=<path>` |
| `/api/docs` | Public | Scalar UI |
| `/api/openapi` | Public | Static OpenAPI spec |
| `/api/v1/*` | Public endpoint | Auth handled per-route via `requireAuth()` |

---

## 12. Discovery Gaps

| # | Gap | Severity | Notes |
|---|---|---|---|
| 1 | No test framework in target repo | HIGH | Zero test files, zero test scripts, no CI/CD. QA repo provides framework; target provides app-under-test. |
| 2 | No CI/CD pipeline | MEDIUM | No GitHub Actions workflows. Quality gates are manual (`bun run repo:check`). Test automation needs its own CI. |
| 3 | Secret isolation depends on DB role grants | MEDIUM | `qa_inspector_ro` / `qa_inspector_rw` roles must exist in Supabase. Migration 0011 assumes they do. If unconfigured, secret tables are unprotected. |
| 4 | QA seed scripts must target `*_secrets` tables | LOW | After migration 0012, legacy hash columns are gone. QA seed scripts must write to `access_token_secrets` etc. |
| 5 | Idempotency keys lack TTL cleanup | LOW | No cron job to purge expired rows. Table grows unbounded. |
| 6 | No in-app rate limiting | MEDIUM | Relies on Vercel / Supabase platform-level rate limiting. |
| 7 | Magic link flow requires live Supabase auth | HIGH | `POST /api/v1/auth/magic-link` calls `signInWithOtp()` — untestable in isolation without a real Supabase project. |
| 8 | Resend email not active in MVP | LOW | `RESEND_API_KEY` optional; email sending is stubbed or not yet built. |
| 9 | No API versioning beyond `/v1` | LOW | Single version; no deprecation strategy for breaking changes. |

---

## 13. QA Relevance

### Test Setup Requirements

QA tests targeting this backend need:

1. **A running instance** — either local (`bun run dev` on `localhost:3000`) or staging (`https://staging-upexbunkai.vercel.app`).
2. **Valid Supabase credentials** — `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY` set in `.env`.
3. **Test users** — at least two Supabase auth users (owner + member) with known credentials.
4. **A seeded workspace** — created via `POST /api/v1/auth/signup` (bootstraps user + workspace) or direct `bunkai_bootstrap_workspace` RPC.

### Database Seeding Needs

| Artifact | How to create | Notes |
|---|---|---|
| User + workspace | `POST /api/v1/auth/signup` | Returns PAT + workspace; one call does both |
| Secondary user | `POST /api/v1/auth/signup` with different email | Can then be invited to first workspace via `/api/v1/workspaces/[id]/invites` |
| PAT token | `POST /api/v1/tokens` (cookie auth) or `POST /api/v1/auth/signin` | Stores token for Bearer-auth tests |
| Workspace invite | `POST /api/v1/workspaces/[id]/invites` | Returns invite with token for acceptance testing |
| ATC data | `POST /api/v1/atcs` (not yet implemented in v1 routes) | May need direct DB insertion via admin client |

### Auth Requirements for Testing

| Test scenario | Auth method | Setup needed |
|---|---|---|
| Unauthenticated access | No auth header | None — just hit the endpoint |
| Browser session (cookie) | Supabase session cookie | Sign in via magic link or password flow in browser context |
| CLI / agent (Bearer) | `Authorization: Bearer bk_pat_<prefix>.<secret>` | Mint PAT via cookie auth first, store the returned token string |
| Admin / seed operations | Admin client (`SUPABASE_SERVICE_ROLE_KEY`) | Direct Supabase JS client with service_role key; bypasses RLS |

### Key Files for QA Integration

| File | Role |
|---|---|
| `lib/env.ts` | Runtime env validation — tests must satisfy this schema or the server won't start |
| `lib/supabase/admin.ts` | Admin client factory — used by test fixtures for DB seeding and cleanup |
| `lib/types/supabase.ts` | Auto-generated DB types — type-safe test data factories |
| `lib/api/handler.ts` | Error envelope contract — tests should assert on `error.code`, not `error.message` |
| `lib/api/error-envelope.ts` | `ApiError` class + `API_ERROR_CODES` — re-export in test utilities |
| `lib/api/idempotency.ts` | Idempotency key contract — every POST request in test suites should include a unique `Idempotency-Key` |
| `public/openapi.json` | Machine-readable API contract — feed into test generation tools |
| `supabase/migrations/` | Full DB schema — reference for test data factories and cleanup queries |
