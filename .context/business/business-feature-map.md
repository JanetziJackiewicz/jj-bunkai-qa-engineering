# Business Feature Map — Bunkai TMS

> Generated: 2026-07-16
> Sources: upex-bunkai-tms (source code, API routes, DB schema, UI components, package.json, SRS, business-data-map, domain glossary)
> Complement to: `business-data-map.md` (data-centric)

---

## 1. Inventory Summary

| Category   | Features | Status         |
|------------|----------|----------------|
| Core       | 7        | Stable         |
| Secondary  | 3        | Stable         |
| Beta       | 0        | —              |
| Planned    | 5        | In Development |

**Total: 15 features** across 4 domains (Auth, Multi-tenancy, Core Domain, Platform API).

---

## 2. Feature Catalog (by Domain)

### Domain: Authentication

#### Feature: Magic-Link Authentication

| Aspect        | Value                      |
|---------------|----------------------------|
| **ID**        | FEAT-001                   |
| **Status**    | Stable                     |
| **Endpoints** | `POST /api/v1/auth/magic-link` |
| **UI**        | `app/(auth)/login/page.tsx` |
| **Users**     | Unauthenticated (public)   |
| **Dependencies** | Supabase GoTrue, Resend (configured, not sending) |
| **Evidence**  | `app/api/v1/auth/magic-link/route.ts` |

**Capabilities:**
- [x] Email-based OTP magic-link login (no password required)
- [x] Uniform `{ ok: true }` response — no user enumeration
- [x] Rate limiting delegated to Supabase GoTrue
- [x] Audit trail via `magic_link_tokens` + `magic_link_token_secrets`
- [x] `next` redirect parameter with open-redirect guard
- [ ] Actual email delivery (Resend configured but not sending in MVP)

---

#### Feature: Headless Sign-In

| Aspect        | Value                      |
|---------------|----------------------------|
| **ID**        | FEAT-002                   |
| **Status**    | Stable                     |
| **Endpoints** | `POST /api/v1/auth/signin` |
| **UI**        | None (CLI/CI only)         |
| **Users**     | Unauthenticated (public)   |
| **Dependencies** | Supabase GoTrue, PAT minting (`lib/api/pat.ts`) |
| **Evidence**  | `app/api/v1/auth/signin/route.ts` |

**Capabilities:**
- [x] Email + password authentication against Supabase GoTrue
- [x] Uniform 401 on any failure — no existence leak
- [x] PAT minted in same response for immediate API access
- [x] Session cookies set on response for browser follow-ups
- [x] Configurable PAT scopes, name, and expiry

---

#### Feature: Headless Sign-Up

| Aspect        | Value                      |
|---------------|----------------------------|
| **ID**        | FEAT-003                   |
| **Status**    | Stable                     |
| **Endpoints** | `POST /api/v1/auth/signup` |
| **UI**        | None (CLI/CI only)         |
| **Users**     | Unauthenticated (public)   |
| **Dependencies** | Supabase Admin API, PAT minting |
| **Evidence**  | `app/api/v1/auth/signup/route.ts` |

**Capabilities:**
- [x] User provisioning via Supabase Admin API (email confirmation skipped)
- [x] Duplicate email → 409 conflict
- [x] Auto-sign-in + PAT minted in single response
- [x] Optional PAT name, scopes, and expiry

---

### Domain: Multi-tenancy

#### Feature: Workspace Management

| Aspect        | Value                      |
|---------------|----------------------------|
| **ID**        | FEAT-004                   |
| **Status**    | Stable                     |
| **Endpoints** | `POST /api/v1/workspaces`, `GET /api/v1/workspaces`, `GET /api/v1/workspaces/{id}`, `PATCH /api/v1/workspaces/{id}` |
| **UI**        | `app/(app)/onboarding/page.tsx`, `components/layout/WorkspaceSwitcher.tsx`, `components/layout/Sidebar.tsx` |
| **Users**     | Authenticated (all roles); PATCH = owner only |
| **Dependencies** | `bunkai_bootstrap_workspace` SECURITY DEFINER RPC |
| **Evidence**  | `app/api/v1/workspaces/route.ts`, `app/api/v1/workspaces/[id]/route.ts` |

**Capabilities:**
- [x] Atomic workspace creation via RPC (creates workspace + enrols owner)
- [x] Slug uniqueness enforced at DB level
- [x] Reserved slug rejection (admin, api, app, auth, etc.)
- [x] Workspace rename (owner only via RLS)
- [x] List workspaces (cookie session or PAT bearer)
- [x] Workspace plan field (community, cloud, enterprise — community is default)
- [ ] Workspace deletion
- [ ] Plan tier changes

---

#### Feature: Workspace Member Invites

| Aspect        | Value                      |
|---------------|----------------------------|
| **ID**        | FEAT-005                   |
| **Status**    | Stable                     |
| **Endpoints** | `POST /api/v1/workspaces/{id}/invites`, `GET /api/v1/workspaces/{id}/invites`, `POST /api/v1/workspaces/{id}/invites/{inviteId}` (rotate), `DELETE /api/v1/workspaces/{id}/invites/{inviteId}` (revoke), `POST /api/v1/invites/accept` |
| **UI**        | `app/(app)/workspaces/[id]/members/page.tsx`, `app/invites/accept/page.tsx` |
| **Users**     | Admin/owner issue+manage invites; any authenticated user accepts |
| **Dependencies** | SHA-256 token hashing, `workspace_invite_secrets` (secret isolation) |
| **Evidence**  | `app/api/v1/workspaces/[id]/invites/route.ts`, `app/api/v1/invites/accept/route.ts` |

**Capabilities:**
- [x] Issue email-based invites with role assignment (viewer/member/admin)
- [x] Token returned once; only SHA-256 hash stored in secret table
- [x] 7-day token expiry
- [x] Invite acceptance with email verification (case-insensitive)
- [x] Token rotation (resend) — resets lifecycle fields
- [x] Soft revocation (revoked_at timestamp)
- [x] Promotes member status `invited` → `active` on acceptance
- [ ] Email delivery of invite tokens (MVP logs URL to console)

---

#### Feature: Active Workspace Switching

| Aspect        | Value                      |
|---------------|----------------------------|
| **ID**        | FEAT-006                   |
| **Status**    | Stable                     |
| **Endpoints** | `POST /api/v1/me/active-workspace` |
| **UI**        | `components/layout/WorkspaceSwitcher.tsx` |
| **Users**     | Authenticated (workspace members) |
| **Dependencies** | `bk_active_ws` cookie (httpOnly, 90-day) |
| **Evidence**  | `app/api/v1/me/active-workspace/route.ts` |

**Capabilities:**
- [x] Set active workspace via POST with UUID
- [x] Server-side membership verification via RLS
- [x] httpOnly, SameSite=Lax, 90-day cookie persistence
- [x] Separate from Supabase JWT — application-level cookie

---

### Domain: Core Domain (TMS)

#### Feature: ATC Authoring

| Aspect        | Value                      |
|---------------|----------------------------|
| **ID**        | FEAT-007                   |
| **Status**    | Stable                     |
| **Endpoints** | Server Actions + `bunkai_save_atc` RPC (no REST API in MVP) |
| **UI**        | `app/(app)/projects/[projectSlug]/atcs/[atcId]/page.tsx`, `components/atcs/AtcEditor.tsx`, `components/atcs/StepEditor.tsx`, `components/atcs/AnchoringPanel.tsx` |
| **Users**     | member, admin, owner       |
| **Dependencies** | Monaco Editor, `bunkai_save_atc` SECURITY INVOKER RPC, PostgreSQL tsvector/GIN |
| **Evidence**  | `app/(app)/projects/[projectSlug]/atcs/[atcId]/page.tsx`, `lib/atc-parse.ts`, `supabase/migrations/0007_save_atc.sql` |

**Capabilities:**
- [x] Create/edit ATCs with title, layer (UI/API/Unit), tags
- [x] Monaco-based editor for step markdown + assertion YAML
- [x] Ordered test steps with input_data and expected fields
- [x] Ordered test assertions
- [x] M:N anchoring to acceptance criteria (at least one required)
- [x] Atomic save via `bunkai_save_atc` RPC (single transaction replace)
- [x] Version auto-increment on each save
- [x] Full-text search on title + tags (PostgreSQL tsvector + GIN index)
- [x] Project-unique slug
- [x] ATC status tracking (unrun/running/pass/fail/blocked/skipped)
- [x] User story binding (one story per ATC)
- [ ] ATC execution engine (status set manually in MVP)
- [ ] Dedicated REST API for ATCs (CRUD routes)
- [ ] ATC import/export

---

#### Feature: Module Tree Organization

| Aspect        | Value                      |
|---------------|----------------------------|
| **ID**        | FEAT-008                   |
| **Status**    | Stable                     |
| **Endpoints** | Via direct Supabase client calls (no dedicated API route) |
| **UI**        | `app/(app)/projects/[projectSlug]/page.tsx`, `lib/tree.ts` |
| **Users**     | All workspace members (viewer+ read; member+ write) |
| **Dependencies** | `buildModuleTree()` pure function, recursive CTE queries |
| **Evidence**  | `lib/tree.ts`, `lib/types.ts` (ModuleTreeNode) |

**Capabilities:**
- [x] Self-referential module hierarchy (parent_module_id)
- [x] Max depth 6 (CHECK constraint)
- [x] Materialized `path` for efficient tree traversal
- [x] Position-based ordering at every level
- [x] Modules contain user stories → acceptance criteria → ATCs
- [x] `buildModuleTree()` — pure function, no I/O
- [x] Enriched nodes with stories, ACs, and ATCs
- [ ] Circular reference detection

---

#### Feature: Project Management

| Aspect        | Value                      |
|---------------|----------------------------|
| **ID**        | FEAT-009                   |
| **Status**    | Stable                     |
| **Endpoints** | Via direct Supabase client calls (CRUD proxied via RLS) |
| **UI**        | `app/(app)/projects/page.tsx`, `app/(app)/projects/[projectSlug]/page.tsx`, `components/atcs/AtcTable.tsx` |
| **Users**     | All workspace members (viewer+ read; member+ write) |
| **Dependencies** | TanStack Table, Supabase RLS |
| **Evidence**  | `app/(app)/projects/page.tsx`, `app/(app)/projects/[projectSlug]/page.tsx` |

**Capabilities:**
- [x] Project listing with TanStack Table (search, sort)
- [x] Project detail with ATC table grouped by module tree
- [x] Workspace-unique slug
- [x] RLS-enforced CRUD (viewer=read, member+=write)

---

#### Feature: User Story & Acceptance Criteria Management

| Aspect        | Value                      |
|---------------|----------------------------|
| **ID**        | FEAT-010                   |
| **Status**    | Stable                     |
| **Endpoints** | Via direct Supabase client calls |
| **UI**        | Module tree sidebar, ATC editor story selector |
| **Users**     | All workspace members (viewer+ read; member+ write) |
| **Dependencies** | Jira external_id/external_url (passive link) |
| **Evidence**  | `supabase/migrations/0003_authoring.sql`, `app/(app)/projects/[projectSlug]/page.tsx` |

**Capabilities:**
- [x] User stories with external_id + external_url (Jira linking)
- [x] Sortable acceptance criteria per story
- [x] Story deletion RESTRICTED if ATCs reference it
- [x] RLS-enforced CRUD
- [ ] Active Jira sync (import/export)

---

### Domain: Platform API

#### Feature: Personal Access Token (PAT) Management

| Aspect        | Value                      |
|---------------|----------------------------|
| **ID**        | FEAT-011                   |
| **Status**    | Stable                     |
| **Endpoints** | `POST /api/v1/tokens`, `GET /api/v1/tokens`, `DELETE /api/v1/tokens/{id}` |
| **UI**        | Settings/API tokens page (inferred — token management UI) |
| **Users**     | Authenticated (session cookie required — PATs cannot mint PATs) |
| **Dependencies** | `access_token_secrets` (secret isolation), bearer middleware |
| **Evidence**  | `app/api/v1/tokens/route.ts`, `app/api/v1/tokens/[id]/route.ts`, `lib/api/pat.ts` |

**Capabilities:**
- [x] Issue scoped PATs (`atc:read`, `atc:write`, `run:execute`, `workspace:admin`)
- [x] Raw token returned once at creation; only SHA-256 stored
- [x] Token prefix `bk_pat_` for secret scanning tools
- [x] Configurable expiry (up to 365 days) or never-expires
- [x] Optional workspace_id scoping
- [x] List own tokens (without secrets)
- [x] Soft revocation (revoked_at timestamp; no hard delete)
- [x] RLS enforces ownership (list/delete own tokens only)

---

#### Feature: Bearer Token Middleware

| Aspect        | Value                      |
|---------------|----------------------------|
| **ID**        | FEAT-012                   |
| **Status**    | Stable                     |
| **Endpoints** | All `/api/v1/*` endpoints |
| **UI**        | None (middleware, invisible) |
| **Users**     | CLI/CI/agents via PATs    |
| **Dependencies** | `access_token_secrets`, SHA-256 constant-time compare |
| **Evidence**  | `lib/api/middleware/bearer.ts`, `lib/api/auth.ts` |

**Capabilities:**
- [x] O(1) token lookup via indexed `token_prefix`
- [x] SHA-256 constant-time comparison of provided secret vs stored hash
- [x] Revocation check (`revoked_at IS NULL`)
- [x] Expiry check (`expires_at > now()`)
- [x] Scope propagation to route handlers
- [x] Dual-mode auth resolution (PAT first, fallback to cookie session)
- [x] Uniform error on any verification failure — no leak

---

#### Feature: User Introspection

| Aspect        | Value                      |
|---------------|----------------------------|
| **ID**        | FEAT-013                   |
| **Status**    | Stable                     |
| **Endpoints** | `GET /api/v1/me` |
| **UI**        | WorkspaceSwitcher, Sidebar (reads workspace list) |
| **Users**     | Authenticated (cookie or PAT) |
| **Dependencies** | Dual-mode auth resolution |
| **Evidence**  | `app/api/v1/me/route.ts` |

**Capabilities:**
- [x] Return user identity, workspaces, active workspace
- [x] Auth source disclosure (`cookie` vs `bearer`)
- [x] PAT scopes in bearer mode
- [x] `bk_active_ws` cookie resolution with fallback
- [x] Bearer email resolution best-effort (does not break response)

---

#### Feature: API Health & Discovery

| Aspect        | Value                      |
|---------------|----------------------------|
| **ID**        | FEAT-014                   |
| **Status**    | Stable                     |
| **Endpoints** | `GET /api/v1`, `GET /api/health`, `GET /api/openapi` |
| **UI**        | Scalar UI at `/api/docs` |
| **Users**     | Public (no auth required)  |
| **Dependencies** | `zod-to-openapi`, Scalar API Reference |
| **Evidence**  | `app/api/v1/route.ts`, `app/api/v1/health/route.ts`, `lib/openapi/registry.ts` |

**Capabilities:**
- [x] API version banner (`GET /api/v1`)
- [x] Health check (`GET /api/v1/health`)
- [x] Programmatic OpenAPI 3.1 spec (`GET /api/openapi`)
- [x] Scalar interactive docs at `/api/docs`
- [x] CORS preflight (OPTIONS handler)

---

#### Feature: Idempotency

| Aspect        | Value                      |
|---------------|----------------------------|
| **ID**        | FEAT-015                   |
| **Status**    | Stable                     |
| **Endpoints** | All POST endpoints via `withApiHandler` middleware |
| **UI**        | None (middleware)          |
| **Users**     | All authenticated API callers |
| **Dependencies** | `idempotency_keys` table, SHA-256 request hashing |
| **Evidence**  | `lib/api/handler.ts`, `supabase/migrations/0009_cross_cutting.sql` |

**Capabilities:**
- [x] POST replay protection via `Idempotency-Key` header
- [x] 24-hour key TTL
- [x] Response snapshot storage + replay for `succeeded` keys
- [x] Per-user, per-endpoint deduplication

---

### Planned Features

| ID | Feature | Evidence | Estimated Status |
|----|---------|----------|------------------|
| FEAT-016 | ATC Execution Engine | `atcs.status` has execution states; status set manually in MVP | Planned — no execution code |
| FEAT-017 | Jira Integration (Active Sync) | `user_stories.external_id`/`external_url` present; no sync code | Planned — data model ready |
| FEAT-018 | Email Delivery (Resend) | `RESEND_API_KEY` configured; send calls gated | Planned — gated in MVP |
| FEAT-019 | User View State Persistence | `user_view_state` table created; no client read/write code | Planned — schema ready |
| FEAT-020 | Workspace Plan Tiers (cloud/enterprise) | `workspaces.plan` CHECK constraint; no feature gating logic | Stub — future monetization |

---

## 3. CRUD Matrix

| Entity  | Create | Read | Update | Delete | Evidence     |
|---------|--------|------|--------|--------|--------------|
| Workspace | ✅ | ✅ | ⚠️ Name only | ❌ | `POST /workspaces`, `PATCH /workspaces/{id}` |
| Workspace Member | ⚠️ Via invite | ✅ | ⚠️ Status/role (admin) | ❌ | `POST /invites`, `workspace_members` RLS |
| Workspace Invite | ✅ | ✅ (admin) | ⚠️ Rotate/revoke | ⚠️ Soft revoke | `POST /invites`, `DELETE /invites/{id}` |
| Project | ✅ | ✅ | ✅ | ⚠️ CASCADE from workspace | Supabase client via RLS |
| Module | ✅ | ✅ | ✅ | ⚠️ CASCADE from project | Supabase client via RLS |
| User Story | ✅ | ✅ | ✅ | ⚠️ RESTRICT if ATCs exist | Supabase client via RLS |
| Acceptance Criterion | ✅ | ✅ | ✅ | ❌ | Supabase client via RLS |
| ATC | ✅ | ✅ | ✅ | ⚠️ CASCADE from project | `bunkai_save_atc` RPC + Supabase client |
| ATC Step | ⚠️ Via ATC save | ✅ | ⚠️ Via ATC save | ⚠️ Via ATC save (replace) | `bunkai_save_atc` RPC |
| ATC Assertion | ⚠️ Via ATC save | ✅ | ⚠️ Via ATC save | ⚠️ Via ATC save (replace) | `bunkai_save_atc` RPC |
| ATC-AC Anchor | ⚠️ Via ATC save | ✅ | ⚠️ Via ATC save | ⚠️ Via ATC save (replace) | `bunkai_save_atc` RPC |
| Access Token (PAT) | ✅ | ✅ (own) | ❌ | ⚠️ Soft revoke | `POST /tokens`, `DELETE /tokens/{id}` |
| Access Token Secret | ⚠️ Via PAT mint | ❌ | ❌ | ❌ | service_role only |
| Idempotency Key | ⚠️ Via middleware | ⚠️ Own only | ⚠️ Via middleware | ❌ | `idempotency_keys` table |
| Activity Log | ⚠️ Via middleware | ✅ (members) | ❌ | ❌ | `activity_log` table |
| Feature Flag | ⚠️ service_role | ✅ (auth) | ⚠️ service_role | ❌ | `feature_flags` table |
| User View State | ⚠️ Via future UI | ⚠️ Own only | ⚠️ Via future UI | ❌ | `user_view_state` table |

**Legend:** ✅ Full, ⚠️ Partial/conditional/indirect, ❌ Not available

---

## 4. API Endpoint Inventory

### Auth

| Method | Endpoint | Purpose | Auth |
|--------|----------|---------|------|
| POST | `/api/v1/auth/magic-link` | Request magic-link OTP email | Public |
| POST | `/api/v1/auth/signin` | Email+password sign-in, returns session + PAT | Public |
| POST | `/api/v1/auth/signup` | Create user + sign in + mint PAT | Public |

### Workspaces

| Method | Endpoint | Purpose | Auth |
|--------|----------|---------|------|
| POST | `/api/v1/workspaces` | Create workspace (bootstrap RPC) | Session cookie |
| GET | `/api/v1/workspaces` | List user's workspaces | Cookie or PAT |
| GET | `/api/v1/workspaces/{id}` | Get single workspace | Cookie or PAT |
| PATCH | `/api/v1/workspaces/{id}` | Rename workspace (owner only) | Session cookie |

### Invites

| Method | Endpoint | Purpose | Auth |
|--------|----------|---------|------|
| POST | `/api/v1/workspaces/{id}/invites` | Issue invite (admin/owner) | Session cookie |
| GET | `/api/v1/workspaces/{id}/invites` | List invites (admin/owner) | Session cookie |
| POST | `/api/v1/workspaces/{id}/invites/{inviteId}` | Rotate invite token | Session cookie |
| DELETE | `/api/v1/workspaces/{id}/invites/{inviteId}` | Revoke invite | Session cookie |
| POST | `/api/v1/invites/accept` | Accept invite | Session cookie |

### Tokens

| Method | Endpoint | Purpose | Auth |
|--------|----------|---------|------|
| POST | `/api/v1/tokens` | Mint PAT | Session cookie |
| GET | `/api/v1/tokens` | List own PATs | Session cookie |
| DELETE | `/api/v1/tokens/{id}` | Soft-revoke PAT | Session cookie |

### User

| Method | Endpoint | Purpose | Auth |
|--------|----------|---------|------|
| GET | `/api/v1/me` | User introspection (identity + workspaces) | Cookie or PAT |
| POST | `/api/v1/me/active-workspace` | Switch active workspace | Session cookie |

### Meta

| Method | Endpoint | Purpose | Auth |
|--------|----------|---------|------|
| GET | `/api/v1` | API version banner + links | Public |
| GET | `/api/v1/health` | Health check | Public |
| GET | `/api/openapi` | OpenAPI 3.1 spec | Public |

**Total: 15 endpoint files, 17 unique operations (includes CORS OPTIONS and OpenAPI)**

---

## 5. UI Component Inventory

### Pages

| Route | Page | Feature | Auth Required |
|-------|------|---------|---------------|
| `/` | Landing/redirect | Entry point | No |
| `/(auth)/login` | Login page | FEAT-001 Magic-Link | No |
| `/(app)/onboarding` | Workspace creation wizard | FEAT-004 Workspace Mgmt | Yes |
| `/(app)/projects` | Project listing | FEAT-009 Project Mgmt | Yes |
| `/(app)/projects/[slug]` | Project detail + module tree | FEAT-008 Module Tree, FEAT-009 Project Mgmt | Yes |
| `/(app)/projects/[slug]/atcs/[id]` | ATC editor | FEAT-007 ATC Authoring | Yes |
| `/(app)/workspaces/[id]/members` | Member management | FEAT-005 Invites | Yes |
| `/invites/accept` | Invite redemption | FEAT-005 Invites | Yes |
| `/api/docs` | Scalar API docs | FEAT-014 API Discovery | No |
| `/design-tokens` | Visual reference | — | No |
| `/qa` | QA tooling page | — | No |

### Layout Components

| Component | File | Purpose |
|-----------|------|---------|
| Sidebar | `components/layout/Sidebar.tsx` | Navigation: workspace tree, project links |
| Topbar | `components/layout/Topbar.tsx` | Search, workspace switcher, user menu |
| WorkspaceSwitcher | `components/layout/WorkspaceSwitcher.tsx` | Active workspace dropdown (FEAT-006) |
| CommandPalette | `components/layout/CommandPalette.tsx` | ⌘K command palette |
| Wordmark | `components/layout/Wordmark.tsx` | Bunkai logo/branding |

### ATC Components

| Component | File | Purpose |
|-----------|------|---------|
| AtcEditor | `components/atcs/AtcEditor.tsx` | Monaco-based ATC editor: title, layer, tags, story selector |
| StepEditor | `components/atcs/StepEditor.tsx` | Markdown step editor with input/expected fields |
| AnchoringPanel | `components/atcs/AnchoringPanel.tsx` | M:N acceptance criterion linking |
| AtcTable | `components/atcs/AtcTable.tsx` | Tabular ATC listing (TanStack Table) |

### Shared UI Primitives (shadcn/ui)

| Component | File | Purpose |
|-----------|------|---------|
| Button | `components/ui/button.tsx` | Action triggers |
| Badge | `components/ui/badge.tsx` | Status/layer labels |
| Card | `components/ui/card.tsx` | Content containers |
| Input | `components/ui/input.tsx` | Form text inputs |
| Label | `components/ui/label.tsx` | Form field labels |
| Tabs | `components/ui/tabs.tsx` | Tabbed interfaces |

### Dialogs & Modals

| Component | Source | Purpose |
|-----------|--------|---------|
| Dialog | `@radix-ui/react-dialog` (via shadcn) | Confirmation dialogs, forms |
| DropdownMenu | `@radix-ui/react-dropdown-menu` (via shadcn) | Workspace switcher, user menu |
| Tooltip | `@radix-ui/react-tooltip` | Contextual help |
| Toast (sonner) | `sonner` | Notification toasts |

### Providers

| Component | File | Purpose |
|-----------|------|---------|
| AuthContext | `components/providers/auth-context.tsx` | React context for browser session state |

---

## 6. Third-Party Integrations

| Service | Purpose | Package | Status | Features Using It |
|---------|---------|---------|--------|-------------------|
| **Supabase Auth (GoTrue)** | Magic-link OTP + password auth + JWT session management | `@supabase/ssr`, `@supabase/supabase-js` | Active | FEAT-001, FEAT-002, FEAT-003 |
| **Supabase Postgres** | Database with RLS, 20 tables, 6 RPC functions, 2 triggers | `@supabase/supabase-js` | Active | All features |
| **Vercel** | Hosting + edge middleware + env secrets | — (platform) | Active | All features (runtime) |
| **Resend** | Transactional email for magic links + invites | — (REST API) | **Configured, not sending** | FEAT-001 magic-link emails |
| **Monaco Editor** | Rich code editor for ATC steps/assertions | `@monaco-editor/react` | Active | FEAT-007 ATC Authoring |
| **TanStack Table** | Sortable, searchable data tables | `@tanstack/react-table` | Active | FEAT-009 Project listing, AtcTable |
| **Scalar** | Interactive OpenAPI documentation | `@scalar/api-reference-react` | Active | FEAT-014 API docs |
| **Radix UI** | Headless UI primitives (dialog, dropdown, tabs, tooltip) | `@radix-ui/react-*` | Active | All UI dialogs/modals |
| **shadcn/ui** | Styled UI component library (Badge, Button, Card, Input, Label, Tabs) | — (vendored) | Active | All forms and views |
| **cmdk** | Command palette (⌘K) | `cmdk` | Active | CommandPalette component |
| **Lucide** | Icon library | `lucide-react` | Active | All iconography |
| **zod** | Schema validation + OpenAPI generation | `zod` | Active | All API endpoints |
| **zod-to-openapi** | Programmatic OpenAPI 3.1 spec from Zod schemas | `@asteasolutions/zod-to-openapi` | Active | FEAT-014 |
| **sonner** | Toast notifications | `sonner` | Active | All toast feedback |
| **Jira** | External issue tracker (passive link via external_id/url) | — (future REST API) | **Passive only** | FEAT-010 Story linking |
| **Supabase Storage** | File attachments for ATCs | — (S3-compatible, future) | **Not active** | — |

---

## 7. Feature Flags and WIP

### Feature Flags

The `feature_flags` table exists in the database schema with columns: `key`, `scope` (`global`/`workspace`), `workspace_id`, `enabled`, `payload` (JSONB). However, **no application-level feature flag reads were found** — the table is a schema stub for future use.

| Flag | Description | Default | Environment |
|------|-------------|---------|-------------|
| — | No feature flags found in application code | — | — |

### WIP / Planned Features

| Planned Feature | Evidence | Estimated Status |
|-----------------|----------|------------------|
| ATC Execution Engine | `atcs.status` CHECK constraint includes execution states (`running`, `pass`, `fail`, `blocked`); `lib/atc-parse.ts` has execution-related constants. No execution code. | Backlog |
| Jira Sync (active) | `user_stories.external_id`/`external_url` fields exist. No Jira REST API client or webhook handler in code. | Backlog |
| Email Delivery (Resend) | `RESEND_API_KEY` in `.env.example`. Email sending calls gated. MVP uses Supabase built-in email. | Gated |
| User View State | `user_view_state` table created (Wave 6 migration). No client read/write code. | Backlog |
| Workspace Plan Tiers | `workspaces.plan` allows `community`/`cloud`/`enterprise`. No billing integration, no tier feature gating. | Stub |
| ATC REST API | No dedicated `/api/v1/atcs` routes. CRUD done via RPC or direct Supabase client calls in server components. | Planned |
| Webhook Support | No webhook tables, endpoints, or delivery logic. Jira sync and CI notifications would need this. | Not started |
| Rate Limiting Middleware | Comment in code: "Phase F adds a real rate-limit middleware." Only magic-link has per-email throttling via audit table. | Planned |
| Cron Jobs | `idempotency_keys` (24h TTL), `workspace_invites` (7d expiry), `magic_link_tokens` (1h TTL) — no cleanup cron. | Not started |
| Workspace Deletion | No DELETE endpoint. Soft-delete or permanent removal not yet implemented. | Planned |

---

## 8. QA Relevance

### Feature Test Coverage Matrix

| Feature ID | Unit | Integration | E2E | Status      |
|------------|------|-------------|-----|-------------|
| FEAT-001 Magic-Link Auth | ❌ | ❌ | ❌ | Not covered |
| FEAT-002 Headless Sign-In | ❌ | ❌ | ❌ | Not covered |
| FEAT-003 Headless Sign-Up | ❌ | ❌ | ❌ | Not covered |
| FEAT-004 Workspace Mgmt | ❌ | ❌ | ❌ | Not covered |
| FEAT-005 Member Invites | ❌ | ❌ | ❌ | Not covered |
| FEAT-006 Active Workspace | ❌ | ❌ | ❌ | Not covered |
| FEAT-007 ATC Authoring | ❌ | ❌ | ❌ | Not covered |
| FEAT-008 Module Tree | ❌ | ❌ | ❌ | Not covered |
| FEAT-009 Project Mgmt | ❌ | ❌ | ❌ | Not covered |
| FEAT-010 Story & AC Mgmt | ❌ | ❌ | ❌ | Not covered |
| FEAT-011 PAT Management | ❌ | ❌ | ❌ | Not covered |
| FEAT-012 Bearer Middleware | ❌ | ❌ | ❌ | Not covered |
| FEAT-013 User Introspection | ❌ | ❌ | ❌ | Not covered |
| FEAT-014 API Discovery | ❌ | ❌ | ❌ | Not covered |
| FEAT-015 Idempotency | ❌ | ❌ | ❌ | Not covered |

**Target app has zero test coverage.** All tests must be built from scratch via this QA repo.

### High-Risk Features (Prioritize Testing)

| Feature | Risk | Reason |
|---------|------|--------|
| FEAT-001 Magic-Link Auth | HIGH | Critical path — broken auth = no access. Dual-mode auth adds complexity. |
| FEAT-007 ATC Authoring | HIGH | Core domain entity. Monaco editor + M:N anchoring + atomic save RPC — highest bug surface. |
| FEAT-004 Workspace Mgmt | HIGH | Multi-tenant boundary. Incorrect onboarding = support tickets. |
| FEAT-005 Member Invites | HIGH | Role assignment gates all downstream access. Invite expiry/revocation edge cases. |
| FEAT-011 PAT Management | MEDIUM | CLI/CI integration surface. Token secret shown once — verify cannot be retrieved. |
| FEAT-012 Bearer Middleware | MEDIUM | Auth gate for all API access. Scope gating correctness is critical. |
| FEAT-008 Module Tree | MEDIUM | Recursive tree with materialized path. Edge cases at depth limit, orphan handling. |
| FEAT-010 Story & AC Mgmt | LOW | Passive link to Jira. FK RESTRICT on story delete with linked ATCs is the key guard. |
| FEAT-006 Active Workspace | LOW | Cookie-based preference. Membership verification prevents spoofing. |
| FEAT-015 Idempotency | LOW | 24h TTL, per-user dedup. Key reuse edge cases. |

### RBAC Testing Matrix (Roles × Operations)

| Operation | viewer | member | admin | owner |
|-----------|--------|--------|-------|-------|
| Read workspace data | ✅ | ✅ | ✅ | ✅ |
| Create/edit ATCs | ❌ | ✅ | ✅ | ✅ |
| Invite members | ❌ | ❌ | ✅ | ✅ |
| Rename workspace | ❌ | ❌ | ❌ | ✅ |
| Issue/revoke PATs (own) | ✅ | ✅ | ✅ | ✅ |
| Read secret tables | ❌ | ❌ | ❌ | ❌ |

### Secret Isolation Verification

| Table | anon | authenticated | qa_inspector_ro | qa_inspector_rw |
|-------|------|-------------|-----------------|-----------------|
| `access_token_secrets` | ❌ | ❌ | ❌ | ❌ |
| `magic_link_token_secrets` | ❌ | ❌ | ❌ | ❌ |
| `workspace_invite_secrets` | ❌ | ❌ | ❌ | ❌ |

Only `service_role` has access to secret tables. This is a deliberate security property from Migration 0011.

---

## 9. Discovery Gaps

| # | Gap | Impact | Suggested Resolution |
|---|-----|--------|---------------------|
| GAP-01 | **Zero test coverage** — no test files in target repo. Feature map coverage matrix is entirely empty. | HIGH — no regression safety net for any feature. | Build test framework via this QA repo. Prioritize FEAT-001 (auth) and FEAT-007 (ATC) first. |
| GAP-02 | **No CI/CD pipeline** — zero GitHub Actions workflows. | HIGH — no automated quality gates on PR. | Configure GitHub Actions for lint, type-check, and E2E test runs. |
| GAP-03 | **ATC execution engine absent** — status field supports execution states but no execution code exists. ATCs are static documentation in MVP. | HIGH — core value proposition ("living, traceable acceptance tests") is incomplete without execution. | Backlog for Phase 2. Data model is ready. |
| GAP-04 | **No ATC REST API** — ATC CRUD is RPC-based or via direct Supabase client calls in server components. No dedicated `/api/v1/atcs` routes. | MEDIUM — limits testability and programmatic ATC management. | Add REST endpoints for ATC CRUD (GET list, GET single, DELETE). |
| GAP-05 | **Standalone (non-workspace) ATCs** — `atcs` has a direct `project_id` FK. ATCs not attached to a user story could exist at the DB layer (application enforces binding). | MEDIUM — anchoring moat is application-level, not structural. | Add DB CHECK or trigger to enforce `user_story_id IS NOT NULL` and at least one AC link. |
| GAP-06 | **Resend email gated** — magic links and invites are not delivered via email. Token URLs logged to console. | MEDIUM — onboarding and invitation UX is incomplete. | Activate Resend or mock email in E2E tests. |
| GAP-07 | **No cron jobs for TTL cleanup** — `idempotency_keys` (24h), `workspace_invites` (7d), `magic_link_tokens` (1h) accumulate without cleanup. | LOW — storage bloat over time. | Enable `pg_cron` on Supabase or add application-level cleanup. |
| GAP-08 | **Feature flags table unused** — `feature_flags` table exists but no application code reads it. | LOW — schema stub without consumer. | Either wire up application-level flag reads or remove the table. |
| GAP-09 | **No rate limiting at infrastructure level** — only magic-link has per-email throttling via audit table. | LOW — `/api/v1/*` endpoints lack abuse protection. | Add Vercel WAF rules or `@upstash/ratelimit`. |
| GAP-10 | **Jira sync passive only** — `external_id`/`external_url` fields exist but no active sync or webhook integration. | LOW — manual Jira linking works; bidirectional sync is planned. | Implement Jira REST API integration behind a feature flag. |
| GAP-11 | **No monitoring/observability** — no OpenTelemetry, Sentry, or log aggregation. | LOW — hard to diagnose production issues. | Add Sentry for error tracking. |
| GAP-12 | **Module tree circular reference detection** — `buildModuleTree()` has no guard for circular `parent_module_id` references. | LOW — tree output is logically broken in that scenario. | Add cycle detection or rely on UI preventing circular parent selection. |
| GAP-13 | **`updated_at` trigger inconsistency** — only `atcs` has auto-update trigger. `feature_flags` and `user_view_state` have `updated_at` columns but no trigger. | LOW — stale timestamps on those tables. | Add triggers to remaining tables with `updated_at` columns. |
| GAP-14 | **Workspace plan tier gating** — `plan` supports `community`/`cloud`/`enterprise` but no feature gating logic, no billing integration. | LOW — all users are effectively community tier. | Define tier features when monetization model is decided. |

---

## Cross-Reference with business-data-map.md

| Data Map Entity | Corresponding Feature | CRUD Coverage | Notes |
|-----------------|----------------------|---------------|-------|
| Workspace | FEAT-004 | ✅ | Full CRUD except DELETE |
| Workspace Member | FEAT-005 | ✅ | Via invite flow |
| Project | FEAT-009 | ✅ | Via direct Supabase client |
| Module | FEAT-008 | ✅ | Via direct Supabase client |
| User Story | FEAT-010 | ✅ | Via direct Supabase client |
| Acceptance Criterion | FEAT-010 | ✅ | Via direct Supabase client |
| ATC | FEAT-007 | ⚠️ | RPC-based save; no REST API |
| ATC Step | FEAT-007 | ⚠️ | Via ATC save RPC only |
| ATC Assertion | FEAT-007 | ⚠️ | Via ATC save RPC only |
| ATC-AC Link | FEAT-007 | ⚠️ | Via ATC save RPC only |
| Access Token | FEAT-011, FEAT-012 | ✅ | Full lifecycle |
| Access Token Secret | FEAT-011, FEAT-012 | ⚠️ | service_role only |
| Workspace Invite | FEAT-005 | ✅ | Full lifecycle |
| Invite Secret | FEAT-005 | ⚠️ | service_role only |
| Magic Link Token | FEAT-001 | ⚠️ | Audit only; no client access |
| Idempotency Key | FEAT-015 | ✅ | Via middleware |
| Activity Log | — | ⚠️ | No dedicated feature; implicit via middleware |
| Feature Flag | — | ⚠️ | Schema exists; no application reads |
| User View State | FEAT-019 (planned) | ❌ | Schema exists; no application writes |

**Orphaned entities**: `activity_log` and `feature_flags` have database tables but no dedicated features. `user_view_state` has a schema but no consumer — mapped to planned FEAT-019.

**Missing persistence**: None. All 10 core features (FEAT-001 through FEAT-015 except planned) have corresponding database entities.

---

*End of Business Feature Map. Generated from source analysis of upex-bunkai-tms (15 API route handlers, 20 DB tables, 16 page components, 16 UI components, 3 middleware layers, 6 RPC functions).*
