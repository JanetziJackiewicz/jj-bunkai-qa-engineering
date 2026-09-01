# Bunkai TMS — System Architecture

> Discovered from source code, database migrations, and configuration.  
> Target: `upex-bunkai-tms` — multi-tenant Test Management System.  
> Date: 2026-07-16

---

## 1. System Overview

Bunkai TMS is a **Next.js 15 App Router monolith** deployed on Vercel, backed by Supabase (Postgres + Auth). It serves multi-tenant workspaces where teams manage projects, modules, user stories, acceptance criteria, and Acceptance Test Cases (ATCs) with a rich Monaco-based editor. A dual-mode auth layer supports browser sessions (Supabase cookie) and CLI/CI-agent Bearer tokens (PATs) for programmatic access.

| Layer | Technology | Version |
|---|---|---|
| Runtime / Framework | Next.js App Router | 15+ |
| Language | TypeScript | 5.x (strict) |
| Database | Supabase (Postgres 15) | — |
| Auth | Supabase Auth (magic-link OTP) | — |
| Styling | Tailwind CSS | 3.x |
| UI Primitives | shadcn/ui (Radix) | latest |
| Code Editor | Monaco Editor (`@monaco-editor/react`) | latest |
| Table | TanStack Table | latest |
| Hosting | Vercel | — |
| Email | Resend (configured, MVP not sending) | — |
| Package Manager | Bun | 1.x |

**Architectural pattern**: Monolithic Next.js App Router — server components, API routes, and middleware co-located in a single Vercel deployment. No separate backend service. The database (Supabase) and auth provider (Supabase Auth) are the only out-of-process dependencies at runtime.

---

## 2. C4 Context Diagram

```mermaid
C4Context
  title System Context — Bunkai TMS

  Person(user, "QA Engineer / Developer", "Creates and manages ATCs, modules, user stories via browser or CLI")

  System(bunkai, "Bunkai TMS", "Multi-tenant Test Management System. Manages projects, modules, user stories, acceptance criteria, and ATCs with a code-aware editor.")

  System_Ext(supabase, "Supabase", "Managed Postgres database + Auth. Handles magic-link OTP login, session cookies, and row-level security enforcement.")
  System_Ext(vercel, "Vercel", "Hosting platform. Serves the Next.js app, handles HTTPS, edge middleware, and environment secrets.")
  System_Ext(jira, "Jira (future)", "External issue tracker. Planned integration: import user stories and sync ATC status.")
  System_Ext(resend, "Resend", "Transactional email delivery. Sends magic-link OTP emails, workspace invites (configured, not active in MVP).")

  Rel(user, bunkai, "Manages ATCs, modules, stories", "HTTPS (browser) / Bearer PAT (CLI)")
  Rel(bunkai, supabase, "Queries data, validates sessions", "PostgREST (HTTPS)")
  Rel(bunkai, jira, "Imports stories, syncs ATC status (planned)", "HTTPS (Jira REST API)")
  Rel(bunkai, resend, "Sends magic-link emails (configured)", "HTTPS (Resend API)")
  Rel(vercel, bunkai, "Hosts and serves", "Internal Vercel runtime")

  UpdateLayoutConfig($c4ShapeInRow="5", $c4BoundaryInRow="1")
```

---

## 3. C4 Container Diagram

```mermaid
C4Container
  title Container Diagram — Bunkai TMS

  Person(user, "User", "QA Engineer or Developer")

  System_Boundary(bunkai_system, "Bunkai TMS (Vercel)") {
    Container(web_app, "Web Application", "Next.js 15 + React Server Components + Tailwind + shadcn/ui", "Server-rendered UI. Renders project tree, ATC tables, and Monaco editor. Browser-side auth via Supabase cookie session.")
    Container(api_routes, "API Routes", "Next.js Route Handlers (app/api/v1/)", "REST API with 15 endpoints. Dual-mode auth (Bearer PAT or cookie session). Zod validation + idempotency middleware.")
    Container(middleware_layer, "Middleware", "middleware.ts", "Route protection — redirects unauthenticated users away from /projects, /onboarding. Session refresh via Supabase SSR cookie helpers.")
  }

  System_Boundary(supabase_cloud, "Supabase Cloud") {
    ContainerDb(supabase_db, "Postgres Database", "Postgres 15 + pgcrypto", "20 tables with full RLS. SECURITY DEFINER helper functions enforce workspace membership. GIN index on ATC full-text search.")
    Container(supabase_auth, "Supabase Auth", "Managed Auth service", "Magic-link OTP flow. Issues JWT session cookies. Auth schema holds user identities.")
  }

  System_Ext(resend, "Resend", "Transactional email API")

  Rel(user, web_app, "Uses", "HTTPS")
  Rel(user, api_routes, "Calls (CLI/CI via PAT)", "HTTPS + Bearer token")
  Rel(web_app, api_routes, "Client-side fetch", "HTTPS + cookie")
  Rel(web_app, supabase_db, "Server Components query directly", "PostgREST (service_role)")
  Rel(api_routes, supabase_db, "CRUD + auth verification", "PostgREST (service_role or user JWT)")
  Rel(middleware_layer, supabase_auth, "Validates session on protected routes", "Supabase SSR client")
  Rel(supabase_auth, resend, "Sends OTP email", "HTTPS (Resend API)")

  UpdateLayoutConfig($c4ShapeInRow="4", $c4BoundaryInRow="2")
```

---

## 4. Component Structure

### 4.1 Directory Layout

```
app/
  (auth)/login/              — Magic-link login form (client component)
  (app)/                     — Authenticated layout shell
    layout.tsx                — Sidebar + Topbar wrapper
    onboarding/               — First-workspace creation wizard
    projects/                 — Project listing (TanStack Table)
      [projectSlug]/          — Project detail + ATC table
        atcs/[atcId]/         — Monaco-based ATC editor
    workspaces/[id]/members/  — Member management (RBAC)
  api/v1/                     — 15 REST endpoints (Route Handlers)
  auth/callback/route.ts      — OTP token exchange → Supabase session
  invites/accept/             — Invite redemption page
  design-tokens/              — Visual reference (colors, typography)
  qa/                         — QA tooling page
lib/
  api/                        — Route handler wrapper, auth, PAT, invite, idempotency, logging
  supabase/                   — client.ts (browser), server.ts (cookie), admin.ts (service_role), rpc.ts, with-workspace.ts
  openapi/registry.ts         — zod-to-openapi schema registry
  types.ts                    — Entity interfaces (Workspace, Project, Module, UserStory, Atc, etc.)
  types/supabase.ts           — Generated Supabase DB types (912 lines)
  env.ts, utils.ts, urls.ts, tree.ts, atc-parse.ts
components/
  atcs/                       — AnchoringPanel, AtcEditor, AtcTable, StepEditor
  layout/                     — Sidebar, Topbar, CommandPalette, Wordmark, WorkspaceSwitcher
  ui/                         — Badge, Button, Card, Input, Label, Tabs (shadcn/ui wrappers)
  providers/auth-context      — React auth context (browser session state)
middleware.ts                 — Route protection (session check on /projects, /onboarding)
```

### 4.2 Component Responsibilities

| Group | Files | Responsibility |
|---|---|---|
| **Layout Shell** | `app/(app)/layout.tsx`, `components/layout/` | Authenticated shell: Sidebar (workspace tree, navigation), Topbar (search, workspace switcher, user menu), CommandPalette (⌘K). |
| **Auth** | `app/(auth)/login/`, `app/auth/callback/route.ts`, `components/providers/auth-context` | Magic-link login form → Supabase OTP send. Callback exchanges OTP for session. Auth context propagates session state to client components. |
| **Onboarding** | `app/(app)/onboarding/` | First-run workspace creation wizard. Only visible when user has zero workspaces. |
| **Projects** | `app/(app)/projects/`, `[projectSlug]/` | Project listing (TanStack Table with search/sort). Project detail shows ATC table grouped by module tree. |
| **ATC Editor** | `app/(app)/projects/[projectSlug]/atcs/[atcId]/`, `components/atcs/` | Monaco-powered ATC editor. AnchoringPanel links ATC to acceptance criteria (M:N). StepEditor manages ordered test steps with input_data/expected. |
| **Member Management** | `app/(app)/workspaces/[id]/members/` | Invite, role assignment (viewer/member/admin), suspend members. |
| **API Routes** | `app/api/v1/` (15 files) | REST endpoints for auth (signin/signup/magic-link), workspaces CRUD, tokens CRUD, invites CRUD + accept, health check, me + active-workspace. |
| **Auth Middleware** | `lib/api/auth.ts`, `lib/api/middleware/bearer.ts` | `requireAuth()` checks Bearer PAT first (prefix lookup → SHA-256 compare → scope check), falls back to Supabase cookie session. `requireScopeOrCookie()` gates Bearer-only endpoints. |
| **API Wrapper** | `lib/api/` | `withApiHandler()` — Zod validation, idempotency key processing, PAT auth, error envelope (`ApiError`), Activity Log writes, logging. |
| **Supabase Clients** | `lib/supabase/` | Three clients: `createClient()` (server — cookie-based, RLS as user), `createBrowserClient()` (client — cookie-based), `createAdminClient()` (service_role — bypasses RLS, used for PAT verification and invite redemption). |
| **OpenAPI Registry** | `lib/openapi/registry.ts` | Programmatic OpenAPI 3.1 spec built from Zod schemas. Served at `/api/docs` via Scalar UI. Registry gathers all endpoint docs at build time. |
| **Entity Types** | `lib/types.ts`, `lib/types/supabase.ts` | Hand-written domain interfaces (19 entities) mirroring the ERD. Auto-generated Supabase DB types from `supabase gen types`. |
| **ATS (Search)** | `lib/atc-parse.ts` | ATC plain-text DSL parser — parses `Given/When/Then` style ATCs into structured steps/assertions. Backs the import/export feature. |
| **Module Tree** | `lib/tree.ts` | Recursive module tree builder — transforms flat module rows with `path` (e.g. `auth/login`) into nested `ModuleTreeNode[]` with child modules, user stories, and ATCs. |

---

## 5. Database Schema

### 5.1 Entity-Relationship Diagram

```mermaid
erDiagram
  workspaces ||--o{ workspace_members : "has members"
  workspaces ||--o{ projects : "owns"
  workspaces ||--o{ access_tokens : "scopes tokens"
  workspaces ||--o{ workspace_invites : "issues"
  workspaces ||--o{ idempotency_keys : "scopes"
  workspaces ||--o{ activity_log : "audits"
  workspaces ||--o{ feature_flags : "overrides"

  projects ||--o{ modules : "contains"
  projects ||--o{ atcs : "owns"
  projects ||--o{ user_view_state : "persists views"

  modules ||--o{ modules : "parent of (self-ref)"
  modules ||--o{ user_stories : "contains"

  user_stories ||--o{ acceptance_criteria : "defines"
  user_stories ||--o{ atcs : "anchored to"

  atcs ||--o{ atc_steps : "has steps"
  atcs ||--o{ atc_assertions : "has assertions"
  atcs ||--o{ atc_acceptance_criteria : "links to AC"

  acceptance_criteria ||--o{ atc_acceptance_criteria : "linked from"

  access_tokens ||--|| access_token_secrets : "secret material"

  magic_link_tokens ||--|| magic_link_token_secrets : "secret material"

  workspace_invites ||--|| workspace_invite_secrets : "secret material"

  auth_users ||--o{ workspace_members : "membership"
  auth_users ||--o{ access_tokens : "owns"
  auth_users ||--o{ workspace_invites : "invited by / accepted by"
  auth_users ||--o{ magic_link_tokens : "audit trail"
  auth_users ||--o{ idempotency_keys : "owns"
  auth_users ||--o{ activity_log : "actor"
  auth_users ||--o{ user_view_state : "owns"
```

### 5.2 Table Detail

| Table | Row Count | Key Columns | Unique Constraints | RLS Policies |
|---|---|---|---|---|
| `workspaces` | low (tens) | id, slug, name, owner_user_id, plan (`community`/`cloud`/`enterprise`), created_at | slug | SELECT (members), INSERT (self-owner), UPDATE/DELETE (owner only) |
| `workspace_members` | medium | workspace_id, user_id, role (`viewer`/`member`/`admin`/`owner`), status (`active`/`invited`/`suspended`), joined_at | PK (workspace_id, user_id) | SELECT (self or admin), INSERT/UPDATE/DELETE (admin/owner) |
| `projects` | low-medium | id, workspace_id, slug, name, description, created_at | (workspace_id, slug) | SELECT (members), CUD (member/admin/owner) |
| `modules` | medium-high | id, project_id, parent_module_id, path (slash-separated), name, position, created_at | (project_id, path) | SELECT (members), CUD (member+) — max depth 6 via CHECK |
| `user_stories` | medium-high | id, module_id, title, description, external_id, external_url, created_at | — | SELECT (members), CUD (member+) |
| `acceptance_criteria` | high | id, user_story_id, title, description, position, created_at | (user_story_id, position) | SELECT (members), CUD (member+) |
| `atcs` | high | id, project_id, module_id, user_story_id, slug, title, layer (`UI`/`API`/`Unit`), version, status (`pass`/`fail`/`blocked`/`skipped`/`running`/`unrun`), tags (text[]), tsv (GIN-indexed), created_at, updated_at | (project_id, slug) | SELECT (members), CUD (member+) |
| `atc_steps` | high (N per ATC) | id, atc_id, position, content, input_data, expected | (atc_id, position) | SELECT (members), CUD (member+) |
| `atc_assertions` | high (N per ATC) | id, atc_id, position, content | (atc_id, position) | SELECT (members), CUD (member+) |
| `atc_acceptance_criteria` | high (M:N) | atc_id, acceptance_criterion_id | PK (atc_id, acceptance_criterion_id) | SELECT (members), CUD (member+) |
| `access_tokens` | low | id, user_id, workspace_id, name, token_prefix (first 12 chars, indexed), hash (nullable — moved to secrets), scopes (text[]), expires_at, revoked_at, last_used_at, created_at | — | SELECT/INSERT/UPDATE (owner only), no DELETE |
| `access_token_secrets` | low (1:1) | token_id (PK/FK), hash (SHA-256 of PAT secret) | — | **No policies** — REVOKED from anon/authenticated/qa_inspector_ro/_rw; service_role only |
| `magic_link_tokens` | medium | id, email, token_hash (nullable), issued_at, expires_at, consumed_at, ip_hash (nullable), user_agent | — | No client policies (service_role only) |
| `magic_link_token_secrets` | medium (1:1) | magic_link_token_id (PK/FK), token_hash, ip_hash | token_hash UNIQUE | **No policies** — REVOKED from anon/authenticated/qa_inspector_ro/_rw; service_role only |
| `workspace_invites` | low | id, workspace_id, email, role, token_hash (nullable), invited_by_user_id, created_at, expires_at, accepted_at, accepted_by_user_id, revoked_at | — | SELECT/INSERT/UPDATE/DELETE (admin/owner) |
| `workspace_invite_secrets` | low (1:1) | invite_id (PK/FK), token_hash (SHA-256) | token_hash UNIQUE | **No policies** — REVOKED from anon/authenticated/qa_inspector_ro/_rw; service_role only |
| `idempotency_keys` | medium (24h TTL) | id, workspace_id, user_id, endpoint, key (Idempotency-Key header), request_hash, status (`pending`/`succeeded`/`failed`), response_snapshot (jsonb), response_status, created_at, expires_at | (user_id, endpoint, key) | SELECT/INSERT/UPDATE (owner only) |
| `activity_log` | high | id, workspace_id, actor_user_id, entity_type, entity_id, action, payload (jsonb), created_at | — | SELECT (workspace members only), no client write policies |
| `feature_flags` | low | id, key, scope (`global`/`workspace`), workspace_id, enabled (boolean), payload (jsonb), created_at, updated_at | (key, scope, workspace_id) | SELECT (global=any auth; workspace=members only), no client write policies |
| `user_view_state` | medium | user_id, project_id, view_kind, state (jsonb), updated_at | PK (user_id, project_id, view_kind) | All operations (owner only) |

### 5.3 RLS Helper Functions

Four `SECURITY DEFINER` functions (set `search_path = ''`, `STABLE`) bypass RLS internally so policy predicates don't recurse infinitely against `workspace_members`:

| Function | Signature | Returns |
|---|---|---|
| `bunkai_is_workspace_member(ws_id)` | (uuid) → boolean | true if caller has active membership in workspace |
| `bunkai_can_write_workspace(ws_id)` | (uuid) → boolean | true if role ∈ (member, admin, owner) and active |
| `bunkai_is_workspace_admin(ws_id)` | (uuid) → boolean | true if role ∈ (admin, owner) and active |
| `bunkai_is_workspace_owner(ws_id)` | (uuid) → boolean | true if role = owner and active |

All four helpers revoke EXECUTE from `anon` and `public` but keep it for `authenticated` (RLS evaluates as the calling role, not as table owner). The `/rpc` surface is read-only membership probing already authorized by the JWT.

---

## 6. Data Flow

### 6.1 Request Flow — Browser Page Load

```mermaid
sequenceDiagram
  actor User
  participant Browser
  participant Middleware as middleware.ts
  participant ServerComponent as Server Component
  participant SupabaseDB as Supabase Postgres
  participant SupabaseAuth as Supabase Auth

  User->>Browser: Navigate to /projects/my-project
  Browser->>Middleware: GET /projects/my-project
  Middleware->>SupabaseAuth: supabase.auth.getUser() (cookie)
  SupabaseAuth-->>Middleware: user session (or null)
  alt no session
    Middleware-->>Browser: 302 → /login?next=/projects/my-project
  else session valid
    Middleware-->>Browser: NextResponse.next() (request passes through)
    Browser->>ServerComponent: Render Server Component
    ServerComponent->>SupabaseDB: SELECT projects WHERE slug = 'my-project' (via createClient — user JWT)
    Note over SupabaseDB: RLS checks: bunkai_is_workspace_member(workspace_id)
    SupabaseDB-->>ServerComponent: project row
    ServerComponent->>SupabaseDB: SELECT modules, user_stories, atcs (parallel)
    SupabaseDB-->>ServerComponent: tree data
    ServerComponent-->>Browser: Pre-rendered HTML
    Browser-->>User: Page visible
  end
```

### 6.2 Auth Flow — Dual-Mode (Cookie vs PAT)

```mermaid
sequenceDiagram
  actor Caller
  participant ApiRoute as /api/v1/*
  participant requireAuth as lib/api/auth.ts
  participant Bearer as lib/api/middleware/bearer.ts
  participant AdminClient as createAdminClient()
  participant SupabaseDB as Supabase Postgres
  participant SupabaseAuth as Supabase Auth

  Caller->>ApiRoute: Request with Authorization header or cookie
  ApiRoute->>requireAuth: requireAuth(request)

  alt Authorization: Bearer bk_pat_<prefix>.<secret>
    requireAuth->>Bearer: requireBearerToken(request)
    Bearer->>Bearer: Parse prefix (first 12 chars) + full secret
    Bearer->>AdminClient: SELECT access_tokens WHERE token_prefix = <prefix>
    AdminClient->>SupabaseDB: (service_role — bypasses RLS)
    SupabaseDB-->>AdminClient: candidate token rows
    Bearer->>AdminClient: SELECT access_token_secrets WHERE token_id IN (...)
    AdminClient->>SupabaseDB: (service_role — secret tables have no RLS policies)
    SupabaseDB-->>AdminClient: SHA-256 hashes
    Bearer->>Bearer: SHA-256(fullSecret) =? stored hash
    Bearer->>Bearer: Check revoked_at IS NULL, expires_at > now()
    Bearer-->>requireAuth: BearerContext { userId, scopes, tokenId, workspaceId }
    requireAuth-->>ApiRoute: ApiAuthContext { source: 'bearer', scopes, ... }
  else No Bearer header — fallback to cookie
    requireAuth->>SupabaseAuth: supabase.auth.getUser() (SSR cookie client)
    SupabaseAuth-->>requireAuth: user session (or null)
    alt session valid
      requireAuth-->>ApiRoute: ApiAuthContext { source: 'cookie', scopes: [] }
    else no session
      requireAuth-->>ApiRoute: ApiError('unauthorized')
    end
  end

  ApiRoute-->>Caller: Response (or 401/403)
```

### 6.3 Magic-Link Login Flow

```mermaid
sequenceDiagram
  actor User
  participant LoginPage as /login
  participant ApiRoute as POST /api/v1/auth/magic-link
  participant SupabaseAuth as Supabase Auth
  participant Resend as Resend API
  participant CallbackRoute as /auth/callback
  participant Middleware as middleware.ts

  User->>LoginPage: Enter email
  LoginPage->>ApiRoute: POST { email }
  ApiRoute->>ApiRoute: Rate-limit check (magic_link_tokens audit)
  ApiRoute->>SupabaseAuth: supabase.auth.signInWithOtp({ email })
  Note over SupabaseAuth: Generates OTP, stores in auth schema
  SupabaseAuth->>Resend: Send email with OTP link
  Resend-->>User: Email with /auth/callback?token_hash=...

  User->>CallbackRoute: Click link (GET /auth/callback?token_hash=...)
  CallbackRoute->>SupabaseAuth: supabase.auth.verifyOtp({ token_hash, type: 'email' })
  SupabaseAuth-->>CallbackRoute: Session (JWT + refresh token)
  CallbackRoute->>CallbackRoute: Set session cookie (Supabase SSR)
  CallbackRoute-->>User: 302 → /projects (or /onboarding if first time)

  User->>Middleware: GET /projects
  Middleware->>SupabaseAuth: supabase.auth.getUser() (cookie)
  SupabaseAuth-->>Middleware: Valid session
  Middleware-->>User: Page rendered (authenticated)
```

---

## 7. External Services

| Service | Purpose | Integration Point | Auth Mechanism | Fallback |
|---|---|---|---|---|
| **Supabase (Database)** | Persistent storage, RLS enforcement | `lib/supabase/server.ts` (user JWT), `lib/supabase/admin.ts` (service_role key) | JWT from Supabase Auth session or `SUPABASE_SECRET_KEY` env var | Self-hosted Postgres (Phase 2) |
| **Supabase (Auth)** | Magic-link OTP authentication, session management | `@supabase/ssr` in middleware.ts, `app/auth/callback/route.ts` | Cookie-based (sb-*-auth-token) | None — auth is mandatory |
| **Vercel** | Hosting, edge middleware, environment secrets | `vercel.json`, Next.js build output | Vercel deploy token | Self-hosted Node/Docker |
| **Resend** | Transactional email delivery (magic links, invites) | `lib/email/resend.ts` (not active in MVP — email templates in place but send calls gated) | `RESEND_API_KEY` env var | SMTP fallback (future) |
| **Jira** | External issue tracker — import stories, sync ATC status | Not yet implemented. Planned integration via Jira REST API v3. | Jira API token (future) | Manual CSV import |

### 7.1 Supabase Environment Variables

| Variable | Role | Used By |
|---|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | PostgREST endpoint | Browser client, SSR client, middleware |
| `SUPABASE_PUBLISHABLE_KEY` | anon key — RLS-enforced | Browser client |
| `SUPABASE_SECRET_KEY` | service_role key — bypasses RLS | Admin client (PAT verification, invite acceptance, idempotency middleware) |
| `SUPABASE_JWT_SECRET` | Sign/verify custom JWTs | Custom JWT flows (future) |

### 7.2 Supabase Database Roles

| Role | Privileges | Used For |
|---|---|---|
| `anon` | Public schema read—policies gate access | Unauthenticated requests (login page API calls) |
| `authenticated` | Public schema read/write—policies gate per row | Browser and SSR client requests (user JWT) |
| `service_role` | Full schema access—bypasses RLS entirely | Admin client (PAT verification, invite redemption, auth callback, secret table access) |
| `qa_inspector_ro` | Read-only—REVOKED from secret tables | QA analytics (future: Allure/CI pipeline DB queries) |
| `qa_inspector_rw` | Read-write—REVOKED from secret tables | QA automation (future: test data seeding) |

---

## 8. Security Architecture

### 8.1 Authentication (AuthN) — Dual-Mode

**Mode 1 — Supabase Cookie Session (browser)**
- User receives magic-link email → clicks → `/auth/callback` exchanges OTP for JWT session.
- Session stored in browser cookies (`sb-<project-ref>-auth-token`).
- `middleware.ts` checks session on every protected route (`/projects`, `/onboarding`). Unauthenticated redirects to `/login?next=...`.
- `@supabase/ssr` `createServerClient` handles cookie refresh/rotation transparently.

**Mode 2 — Bearer PAT (CLI / CI / AI agents)**
- Token format: `bk_pat_<prefix>.<secret>` (prefix = first 12 chars of the base64url secret).
- Stored as SHA-256 hash in `access_token_secrets.hash` (secret isolation — no direct read from the `access_tokens` table).
- `token_prefix` (12-char indexed) enables O(1) prefix lookup before constant-time hash compare.
- All validation failures collapse to uniform `ApiError('unauthorized')` — no leak of which check failed.
- Revocation = `UPDATE revoked_at` (soft delete — tokens remain in audit trail). No DELETE policy.
- Scopes: `atc:read`, `atc:write`, `run:execute`, `workspace:admin`. Cookie sessions are unscoped (RLS is the constraint; endpoints that gate by scope use `requireScopeOrCookie()` which passes cookie sessions through).

### 8.2 Authorization (AuthZ) — RBAC + RLS

**Workspace-level RBAC**:
- Roles: `viewer` (read-only), `member` (read + write), `admin` (member management + invites), `owner` (full control).
- Every table resolves workspace ownership via join chain: `atcs → projects.workspace_id` or `modules → projects.workspace_id` or `user_stories → modules → projects.workspace_id`.
- `viewer` role has no write policies — all tables restrict mutations to `role IN ('member','admin','owner')`.

**RLS strategy — consistent across all 12 entity tables**:
1. All tables have RLS enabled (`ALTER TABLE ... ENABLE ROW LEVEL SECURITY`).
2. SELECT: caller must be an active member of the row's workspace.
3. INSERT/UPDATE/DELETE: caller must have role ≥ member AND be an active member.
4. Special cases: `workspaces` owner-only CUD, `workspace_members` admin-only CUD, `access_tokens` owner-only (no workspace check), `idempotency_keys` owner-only.
5. `SECURITY DEFINER` helper functions (`bunkai_is_workspace_member`, `bunkai_can_write_workspace`, `bunkai_is_workspace_admin`, `bunkai_is_workspace_owner`) prevent infinite recursion in RLS evaluation.
6. `service_role` (admin client) bypasses all RLS — reserved for auth verification, invite acceptance, and secret table access.

### 8.3 Data Protection

**Secret Isolation (migration 0011)**:
- Token hashes moved from main tables to 1:1 sibling tables: `access_token_secrets`, `magic_link_token_secrets`, `workspace_invite_secrets`.
- Sibling tables have no RLS policies — `REVOKE ALL` from `anon`, `authenticated`, `qa_inspector_ro`, `qa_inspector_rw`. Only `service_role` has access.
- QA roles can read user-facing data (ATCs, stories, activity logs) but CANNOT read any auth secret material.
- Legacy columns in main tables made nullable (dropped in migration 0012 after verification).

**Transport Security**:
- All external traffic over HTTPS (Vercel edge TLS termination).
- Supabase PostgREST communication encrypted via TLS.
- Cookie attributes: `httpOnly`, `secure`, `sameSite=lax`.

**Rate Limiting**:
- Magic-link issuance: audit trail in `magic_link_tokens` with per-email rate-limit check (application-layer, not a DB constraint).
- Idempotency keys: 24-hour TTL, bounded by `(user_id, endpoint, key)` unique constraint and `expires_at` index.

---

## 9. Performance Hooks

### 9.1 Caching

| Mechanism | Scope | TTL | Location |
|---|---|---|---|
| Static OpenAPI spec | GET `/api/docs/openapi.json` | 5 minutes (Next.js `revalidate = 300`) | `app/api/v1/route.ts` — exports `GET` with `export const revalidate = 300` |
| Next.js Full Route Cache | Static pages (login, design tokens) | Build-time (ISR not configured) | Vercel edge CDN |
| Client-side cache | TanStack Table state, ATC editor undo stack | Session only | Browser memory |

No server-side query cache layer (e.g., `unstable_cache`, Redis) — each request hits Supabase directly through RLS. Module tree data is assembled per-request from flat queries (no materialized tree views).

### 9.2 Rate Limiting

No framework-level rate limiting detected. The API routes use application-layer checks:
- Magic-link: per-email throttling via `magic_link_tokens` audit table (count recent issuances for email before calling Supabase Auth).
- PAT verification: no rate limit on `/api/v1/*` Bearer validation — mitigated by SHA-256 cost (negligible) and index lookup on `token_prefix`.

Future: Vercel WAF rate-limiting rules or `@upstash/ratelimit` integration for `/api/v1/*` endpoints.

### 9.3 Query Performance

- `atcs.tsv` (tsvector) + GIN index — full-text search on ATC title + tags.
- `workspace_members(user_id)` index — dominant query path for RLS membership checks.
- `idempotency_keys(expires_at)` index — periodic cleanup of expired keys (future cron).
- `activity_log(workspace_id, created_at DESC)` — audit trail pagination.
- Module tree: assembled in-memory via `lib/tree.ts` recursive CTE (bounded by max depth 6).
- No connection pooling required — Vercel serverless functions are short-lived; PostgREST connections are pooled by Supabase.

---

## 10. Discovery Gaps

| ID | Gap | Impact | Mitigation |
|---|---|---|---|
| GAP-01 | **No CI/CD pipeline** — zero GitHub Actions workflows. Lint/type-check/test only run locally via `bun run repo:check`. | No automated quality gates on PR. No regression suite execution. | Configure GitHub Actions for lint, type-check, and E2E test runs. This QA repo will provide the workflow definitions. |
| GAP-02 | **Zero test coverage** — no `*.test.ts`, `*.spec.ts`, or Playwright/Cypress config in the target repo. | No regression safety net for core flows (login, ATC CRUD, workspace membership). | This QA repo provides the test framework. Target app needs Playwright + KATA integration. |
| GAP-03 | **Resend email disabled in MVP** — `RESEND_API_KEY` configured but send calls gated. Magic-link emails delivered via Supabase's built-in email template only. | Workspace invites and custom email notifications not functional. | Mock Resend in E2E tests until email sending is activated. Use Supabase's local email catcher for integration tests. |
| GAP-04 | **No rate limiting at infrastructure level** — only application-layer checks for magic-link. | `/api/v1/*` endpoints vulnerable to brute-force enumeration. | Add Vercel WAF rules or `@upstash/ratelimit` middleware in a future sprint. |
| GAP-05 | **No monitoring/observability** — no OpenTelemetry, Sentry, or logging aggregation. | Hard to diagnose production issues. Errors only visible in Vercel function logs. | Add Sentry for error tracking and `pino` structured logging with a log drain. |
| GAP-06 | **Jira integration not implemented** — import/export and status sync mentioned in types (`external_id`, `external_url`) but no integration code written. | Cannot sync stories/ATCs bi-directionally with Jira. | Stub the Jira integration behind a feature flag (`feature_flags` table). The data model already supports external references via `user_stories.external_id`. |
| GAP-07 | **User view state not implemented** — `user_view_state` table created (Wave 6) but no client code reads/writes it. | Table filters, expanded modules, and editor preferences are lost on page navigation. | Backlogged for Wave 6. Test data seeding for this table should verify the RLS (owner-only) works correctly. |
| GAP-08 | **No backup/DR strategy documented** — Supabase provides Point-in-Time Recovery (PITR) for Pro plans but no configuration verified. | Data loss risk if Supabase project is on Free plan. | Verify PITR is enabled. Document recovery procedure in infrastructure docs. |

---

## 11. QA Relevance

### 11.1 Components to Test

| Priority | Component | Test Type | Rationale |
|---|---|---|---|
| P0 | **Auth flow** — magic-link login, session refresh, PAT bearer auth | E2E + API | Critical path. Broken auth = no access. Dual-mode adds complexity (PAT scope gating, cookie fallback). |
| P0 | **ATC CRUD** — create/edit/delete ATC with steps, assertions, AC anchoring | E2E + API | Core domain entity. Monaco editor, M:N anchoring, version tracking — highest bug surface. |
| P1 | **Workspace onboarding** — first workspace creation, invite acceptance, role changes | E2E | Multi-tenant boundary. Onboarding incorrectly gating users = support tickets. |
| P1 | **Module tree** — create/nest/reorder modules, max depth enforcement (6) | E2E + API | Recursive tree with materialized path — edge cases at depth limit, orphan handling. |
| P1 | **Project management** — create/rename/delete project, slug uniqueness within workspace | API | Slug collision handling, cascade delete verification. |
| P2 | **PAT token management** — issue, list, revoke, last_used_at tracking | API | CLI/CI integration surface. Token prefix collision (astronomically unlikely but must handle). |
| P2 | **Idempotency** — POST replay protection, 24h TTL expiry | API | Idempotency key edge cases: key reuse after TTL, concurrent requests with same key. |
| P2 | **Full-text search** — ATC search by title + tags, GIN index behavior | API | GIN index on tsvector, tag array flattening — verify search precision/recall. |
| P3 | **RBAC enforcement** — viewer cannot write, admin manages members, owner-only workspace mutations | API | RLS policy verification across all 12 entity tables. Most important: secret isolation (QA roles cannot read token hashes). |
| P3 | **Activity log** — audit trail writes, workspace-scoped reads | API | Verify service_role writes and workspace member reads. |

### 11.2 Environment Requirements

| Environment | Supabase Project | Purpose |
|---|---|---|
| **Local Dev** | Local Supabase CLI (`supabase start`) | Developer testing with auto-started Docker containers. Full RLS + migrations. |
| **QA / Staging** | Dedicated Supabase project (e.g., `bunkai-staging`) | E2E test execution. Seeded with representative data. QA inspector roles configured. |
| **Production** | Production Supabase project | Smoke tests only (read-only, non-destructive). |

### 11.3 Test Isolation Needs

| Concern | Mechanism |
|---|---|
| **Data isolation** | Each test file seeds its own workspace + project via `service_role` admin client. Tests within a file share fixtures; files are isolated. |
| **Auth isolation** | Test users created per-suite via Supabase Admin API (`createUser`). PATs provisioned per test file and revoked in teardown. |
| **Email isolation** | Resend gated in MVP. For magic-link tests, use Supabase's `auth.admin.generateLink()` to get OTP directly without sending email. |
| **Rate-limit isolation** | `magic_link_tokens` per-email check must be seeded or cleaned between test runs to avoid false throttling. |
| **Secret isolation** | QA inspector roles verified via direct DB queries — confirm `REVOKE ALL` on `*_secrets` tables is effective. |
