# Bunkai TMS — Functional Specifications

> Derived from source code in `upex-bunkai-tms`. Next.js 15 App Router + Supabase (GoTrue, PostgREST, RLS). Multi-tenant test management system.

---

## 1. Specification Index

| ID | Feature | Category | Priority |
|----|---------|----------|----------|
| FR-001 | Magic-Link Authentication | Auth | Critical |
| FR-002 | Headless Sign-In | Auth | Critical |
| FR-003 | Headless Sign-Up | Auth | Critical |
| FR-004 | Workspace Management | Multi-tenancy | Critical |
| FR-005 | Workspace Member Invites | Multi-tenancy | High |
| FR-006 | Personal Access Token (PAT) Management | Auth / Platform API | Critical |
| FR-007 | ATC Authoring | Core Domain | Critical |
| FR-008 | Module Tree Organization | Core Domain | High |
| FR-009 | User Introspection | Platform API | High |
| FR-010 | Active Workspace Switching | Multi-tenancy | Medium |

---

## 2. FR-001 — Magic-Link Authentication

**Source:** `app/api/v1/auth/magic-link/route.ts`, `magic_link_tokens` table

### 2.1 Overview

| Property | Value |
|----------|-------|
| Endpoint | `POST /api/v1/auth/magic-link` |
| Auth | None (public) |
| Rate Limiting | Delegated to Supabase GoTrue (HTTP 429 mapped to `rate_limited`) |
| OTP TTL | 1 hour (GoTrue default) |
| Response shape | `{ ok: true }` always — no user existence leak |

### 2.2 Functional Requirement

On receipt of a valid email address, the system enqueues a one-time magic-link email via Supabase GoTrue (OTP flow) that authenticates the user in the browser without a password. The response is uniform regardless of whether the email address exists in the system.

### 2.3 Input Specification

| Field | Type | Required | Constraints | Source |
|-------|------|----------|-------------|--------|
| `email` | `string` | Yes | Valid email per RFC 5322, max 254 chars (RFC 5321 §4.5.3.1.3) | Zod `z.string().email().max(254)` |
| `next` | `string` | No | Root-relative path starting `/`, not `//`. Defaults to `/projects`. | Zod `z.string().min(1).refine(startsWith('/') && !startsWith('//'))` |

### 2.4 Validation Rules

```
email: .email() validation → "Invalid email" (Zod default)
email: .max(254)           → "String must contain at most 254 character(s)"
next:  must start with /   → "next must be a root-relative path (e.g. /projects)"
next:  must not start with // → "next must be a root-relative path (e.g. /projects)"
body:  JSON.parse failure  → ApiError('bad_request', 'Request body must be valid JSON.')
```

### 2.5 Processing Logic

1. Parse JSON body; if invalid JSON, throw `bad_request`.
2. Validate `email` and optional `next` against `BodySchema`.
3. Construct `redirect` URL: `{webUrl}/auth/callback?next={encoded next}`.
4. Call `supabase.auth.signInWithOtp({ email, options: { emailRedirectTo: redirect } })`.
5. If GoTrue returns error with status 429, throw `ApiError('rate_limited', ...)`.
6. If GoTrue returns any other error, throw `ApiError('upstream_error', ..., { status })`.
7. Fire-and-forget: call `recordIssuance()` best-effort to insert audit row into `magic_link_tokens` (no blocking).
8. Return `{ ok: true }`.

### 2.6 Output Specification

```json
{ "ok": true }
```

**Error responses:**

| Error Code | HTTP Status | Trigger |
|------------|-------------|---------|
| `bad_request` | 400 | Invalid JSON or Zod validation failure |
| `rate_limited` | 429 | GoTrue rate-limit response |
| `upstream_error` | 502 (or GoTrue status) | Unclassified GoTrue failure |

### 2.7 Business Rules

| ID | Rule |
|----|------|
| BR-001 | Response always returns `{ ok: true }` — no distinction between existing and non-existing emails (no user enumeration vector). |
| BR-002 | Audit rows (`magic_link_tokens` + `magic_link_token_secrets`) are best-effort; a failure in audit recording must never fail the user-facing response. |
| BR-003 | The `next` redirect parameter is validated again at `/auth/callback` (open-redirect guard); the endpoint only checks basic shape. |

### 2.8 Edge Cases

| Scenario | Expected Behaviour |
|----------|-------------------|
| Email does not exist in auth system | Returns `{ ok: true }` — GoTrue still accepts the OTP request |
| Invalid JSON body | 400 `bad_request` |
| `next` value is empty string | Zod rejects (`min(1)`) |
| `next` value is `//evil.com` | Zod rejects (double-slash guard) |
| `next` value is `https://evil.com` | Zod rejects (does not start with `/`) |
| GoTrue returns 429 | 429 `rate_limited` (upstream verbatim) |
| `recordIssuance` throws | Swallowed silently — response already sent with `{ ok: true }` |
---

## 3. FR-002 — Headless Sign-In

**Source:** `app/api/v1/auth/signin/route.ts`, `lib/api/pat.ts`

### 3.1 Overview

| Property | Value |
|----------|-------|
| Endpoint | `POST /api/v1/auth/signin` |
| Auth | None (public) |
| Session | Supabase session cookies set on response |
| PAT | Minted in same response for CLI/agent consumers |

### 3.2 Functional Requirement

Accept email + password credentials, verify them against Supabase GoTrue, and return both a Supabase session (via cookies) and a freshly minted PAT in a single response so CLI and agent consumers can authenticate without a second round trip.

### 3.3 Input Specification

| Field | Type | Required | Constraints | Default |
|-------|------|----------|-------------|---------|
| `email` | `string` | Yes | Valid email, max 254 | — |
| `password` | `string` | Yes | Min 6, max 128 | — |
| `pat_name` | `string` | No | Min 1, max 80 | `'cli-signin'` |
| `pat_scopes` | `string[]` | No | Subset of `['atc:read','atc:write','run:execute','workspace:admin']` | All 4 scopes |
| `pat_expires_in_days` | `number` | No | Positive integer, max 365 | `null` (never expires) |

### 3.4 Validation Rules

```
email:              .email().max(254)
password:           .min(6).max(128)
pat_name:           .min(1).max(80)
pat_scopes[i]:      .enum(['atc:read','atc:write','run:execute','workspace:admin'])
pat_expires_in_days: .int().positive().max(365)
```

### 3.5 Processing Logic

1. Parse JSON body; invalid JSON → 400 `bad_request`.
2. Validate against `BodySchema`.
3. Call `supabase.auth.signInWithPassword({ email, password })`.
4. If `error` or missing `data.user` / `data.session` → 401 `unauthorized` with uniform message `'Invalid email or password.'` (no existence leak).
5. Call `mintPat()` via admin client with `userId`, `name`, `scopes`, `expiresInDays`.
6. Return user summary, session tokens, and PAT data.

### 3.6 Output Specification

```json
{
  "user": { "id": "<uuid>", "email": "<email>" },
  "session": {
    "access_token": "<jwt>",
    "refresh_token": "<token>",
    "expires_at": 1712345678,
    "token_type": "bearer"
  },
  "pat": {
    "token": "bk_pat_<prefix>.<secret>",
    "id": "<uuid>",
    "name": "cli-signin",
    "scopes": ["atc:read", "atc:write", "run:execute", "workspace:admin"],
    "expires_at": null
  },
  "warning": "Store the PAT token now — it cannot be retrieved later."
}
```

### 3.7 Business Rules

| ID | Rule |
|----|------|
| BR-004 | Authentication failure returns uniform 401 — no distinction between "wrong password" and "no such user". |
| BR-005 | PAT token is returned exactly once in the response body; the database stores only `SHA-256(secret)`. |
| BR-006 | Session cookies are set on the response so the same request works for browser follow-ups. |

### 3.8 Edge Cases

| Scenario | Expected Behaviour |
|----------|-------------------|
| Wrong password for valid email | 401 `unauthorized` |
| Email does not exist | 401 `unauthorized` |
| Password < 6 chars | 400 Zod validation error |
| `pat_name` > 80 chars | 400 Zod validation error |
| `pat_expires_in_days` = 366 | 400 Zod validation error |
| PAT mint fails after successful sign-in | 500 `internal_error` |

---

## 4. FR-003 — Headless Sign-Up

**Source:** `app/api/v1/auth/signup/route.ts`, `lib/api/pat.ts`

### 4.1 Overview

| Property | Value |
|----------|-------|
| Endpoint | `POST /api/v1/auth/signup` |
| Auth | None (public) |
| Email Confirmation | Skipped (admin API sets `email_confirm: true`) |
| Response | 201 Created + session + PAT |

### 4.2 Functional Requirement

Provision a new user account with email + password using the Supabase admin API (bypassing email confirmation), then immediately sign the user in and mint a PAT — all in a single request. Reject with 409 if the email already exists.

### 4.3 Input Specification

Same fields as FR-002; `pat_name` defaults to `'cli-signup'` instead of `'cli-signin'`.

### 4.4 Processing Logic

1. Parse JSON body; invalid JSON → 400.
2. Validate against `BodySchema`.
3. Call `admin.auth.admin.createUser({ email, password, email_confirm: true })` via admin client.
4. If `createError.message` includes `'already'` → 409 `conflict`.
5. If other `createError` → `upstream_error`.
6. Call `supabase.auth.signInWithPassword({ email, password })` to establish session cookies.
7. If sign-in fails → 500 `internal_error`.
8. Call `mintPat()` via admin client.
9. Return 201 with user, session, PAT.

### 4.5 Output Specification

```json
{
  "user": { "id": "<uuid>", "email": "<email>" },
  "session": { "access_token": "...", "refresh_token": "...", "expires_at": 1712345678, "token_type": "bearer" },
  "pat": { "token": "bk_pat_<prefix>.<secret>", "id": "<uuid>", "name": "cli-signup", "scopes": [...], "expires_at": null },
  "warning": "Store the PAT token now — it cannot be retrieved later."
}
```
HTTP 201

### 4.6 Business Rules

| ID | Rule |
|----|------|
| BR-007 | Email confirmation is forced `true` via admin API — no confirmation email is sent; suitable for headless QA/CLI flows. |
| BR-008 | Idempotency: duplicate email → 409 conflict. Caller should switch to `/auth/signin`. |
| BR-009 | If user creation succeeds but sign-in fails, the user account exists but the caller does not receive session tokens → 500. |

### 4.7 Edge Cases

| Scenario | Expected Behaviour |
|----------|-------------------|
| Email already registered | 409 `conflict` `"A user with email X already exists."` |
| Supabase admin API fails for non-duplicate reason | 500 `upstream_error` |
| Post-creation sign-in fails (theoretical) | 500 `internal_error` |
| Empty password | 400 Zod validation error (min 6) |

---

## 5. FR-004 — Workspace Management

**Source:** `app/api/v1/workspaces/route.ts`, `app/api/v1/workspaces/[id]/route.ts`, `lib/supabase/rpc.ts` (`bunkai_bootstrap_workspace`)

### 5.1 Overview

| Property | Value |
|----------|-------|
| Endpoints | `POST /api/v1/workspaces`, `GET /api/v1/workspaces`, `GET /api/v1/workspaces/{id}`, `PATCH /api/v1/workspaces/{id}` |
| Auth | Session cookie (POST, GET, PATCH) or Bearer PAT (GET) |
| Bootstrap | Atomic via SECURITY DEFINER RPC `bunkai_bootstrap_workspace` |

### 5.2 Functional Requirement

Allow authenticated users to create workspaces (becoming owner) via atomic RPC bootstrap, list their active memberships, fetch a single workspace, and rename (owner-only). Slug uniqueness is enforced at the DB level with reserved-slug rejection in the application layer.

### 5.3 Input Specification

**POST /api/v1/workspaces:**

| Field | Type | Required | Constraints | Source |
|-------|------|----------|-------------|--------|
| `name` | `string` | Yes | Trimmed, min 1, max 80 | Zod |
| `slug` | `string` | Yes | Min 3, max 40; regex `/^[a-z0-9][a-z0-9-]{1,38}[a-z0-9]$/`; not in RESERVED_SLUGS set | Zod |

**PATCH /api/v1/workspaces/{id}:**

| Field | Type | Required | Constraints |
|-------|------|----------|-------------|
| `name` | `string` | No | Trimmed, min 1, max 80 |
| `id` (path) | `string` | Yes | UUID format |

### 5.4 Validation Rules

```
slug: /^[a-z0-9][a-z0-9-]{1,38}[a-z0-9]$/
  → "Slug must be lowercase letters/digits/hyphens, 3–40 chars, no edge hyphen."
slug: not in RESERVED_SLUGS
  → "Slug is reserved."
slug: DB unique_violation (23505)
  → 409 "Slug \"X\" is already taken."
name: .trim().min(1).max(80)
id:   .uuid() → "Workspace id must be a UUID."
```

**Reserved slugs:** `admin`, `api`, `app`, `auth`, `docs`, `invites`, `login`, `logout`, `onboarding`, `projects`, `public`, `qa`, `settings`, `static`, `workspaces`, `_next`

### 5.5 Processing Logic

**POST:**
1. Authenticate via `supabase.auth.getUser()`; 401 if not signed in.
2. Parse and validate body.
3. Call `supabase.rpc('bunkai_bootstrap_workspace', { p_slug, p_name })`.
4. Map SQLSTATEs: `23505` → 409, `22023` → `validation_failed`, `42501` → `unauthorized`.
5. Re-fetch created workspace by returned `workspaceId`.
6. Return 201 with workspace object.

**GET (list):**
1. Authenticate via `requireAuth` (cookie or bearer).
2. Cookie path: select from `workspaces` via session-scoped client (RLS filters).
3. Bearer path: join `workspace_members` (status = active) → `workspaces!inner` via admin client.
4. Sort by `created_at` ascending.
5. Return `{ workspaces: [...] }`.

**GET (single):**
1. Authenticate via `supabase.auth.getUser()`.
2. Extract UUID from URL path.
3. Select from `workspaces` where `id = parsed.id` via RLS-scoped client.
4. 404 if no row; 500 on DB error.

**PATCH:**
1. Authenticate via `supabase.auth.getUser()`.
2. Extract and validate UUID.
3. Parse body; reject if no `name` provided.
4. Update via session-scoped client — RLS gates to owner only.
5. If zero rows matched → 403 (non-owner or non-existent).

### 5.6 Output Specification

```json
{
  "workspace": {
    "id": "<uuid>",
    "slug": "my-workspace",
    "name": "My Workspace",
    "owner_user_id": "<uuid>",
    "plan": "community",
    "created_at": "2026-01-01T00:00:00Z"
  }
}
```

### 5.7 Business Rules

| ID | Rule |
|----|------|
| BR-010 | Workspace creation is atomic via SECURITY DEFINER RPC: creates the workspace row + enrols the caller as `owner` in `workspace_members` in a single transaction. |
| BR-011 | Only the workspace owner can rename (`PATCH`); enforced by RLS policy on `workspaces`. |
| BR-012 | Bearer-authenticated workspace listing bypasses RLS; the handler enforces membership filtering via explicit `workspace_members` join. |
| BR-013 | Workspace slugs must not shadow Next.js App Router routes (reserved list). |

### 5.8 Edge Cases

| Scenario | Expected Behaviour |
|----------|-------------------|
| Slug with leading hyphen (`-abc`) | Zod rejects (regex) |
| Slug with trailing hyphen (`abc-`) | Zod rejects (regex) |
| Slug in reserved list (`api`) | Zod rejects |
| Slug already taken by another workspace | 409 via DB unique constraint |
| Non-owner PATCH attempt | 403 `forbidden` |
| Bearer token listing — no workspaces joined | Empty array `[]` |
| Invalid UUID in path param | 400 `bad_request` |

---

## 6. FR-005 — Workspace Member Invites

**Source:** `app/api/v1/workspaces/[id]/invites/route.ts`, `app/api/v1/workspaces/[id]/invites/[inviteId]/route.ts`, `app/api/v1/invites/accept/route.ts`, `app/invites/accept/page.tsx`

### 6.1 Overview

| Property | Value |
|----------|-------|
| Endpoints | `POST /api/v1/workspaces/{id}/invites`, `GET /api/v1/workspaces/{id}/invites`, `POST /api/v1/workspaces/{id}/invites/{inviteId}` (rotate), `DELETE /api/v1/workspaces/{id}/invites/{inviteId}` (revoke), `POST /api/v1/invites/accept` |
| Auth | Session cookie required |
| Token Expiry | 7 days from issuance |
| Token Storage | SHA-256 hash in `workspace_invite_secrets` (separate from `workspace_invites`) |

### 6.2 Functional Requirement

Workspace admins/owners can issue email-based invites with a role assignment. The invitee redeems the token (must match email) to join. Invites auto-expire after 7 days; admins can rotate tokens (resend) or revoke.

### 6.3 Input Specification

**POST /api/v1/workspaces/{id}/invites:**

| Field | Type | Required | Constraints |
|-------|------|----------|-------------|
| `email` | `string` | Yes | Valid email, max 254, lowercased on insert |
| `role` | `string` | Yes | Enum: `viewer`, `member`, `admin` (default `member`) |

**POST /api/v1/invites/accept:**

| Field | Type | Required | Constraints |
|-------|------|----------|-------------|
| `token` | `string` | Yes | Min 8, max 256 |

### 6.4 Processing Logic

**Issue invite:**
1. Authenticate user, validate workspace UUID, parse body.
2. Generate raw token via `generateInviteToken()`.
3. SHA-256 hash the raw token.
4. Insert into `workspace_invites` (RLS gates to admin/owner).
5. Insert hash into `workspace_invite_secrets` via admin client.
6. Log `accept_url` to console (MVP — no transactional email yet).
7. Return 201 with raw token + `accept_url` + warning.

**Accept invite:**
1. Authenticate user (must be signed in, must have email).
2. Parse token from body.
3. Hash token, look up `invite_id` in `workspace_invite_secrets`.
4. Load invite metadata from `workspace_invites`.
5. Fail if: token not found, revoked, already accepted, expired, or email mismatch.
6. Upsert into `workspace_members` (promote `invited` → `active`).
7. Stamp `accepted_at` and `accepted_by_user_id` on the invite row.
8. Return `{ ok: true, workspace_id, role }`.

**Rotate token (resend):**
1. Generate new token + hash, set new 7-day expiry.
2. UPDATE `workspace_invites` (RLS-gated): reset `expires_at`, clear `revoked_at`, `accepted_at`, `accepted_by_user_id`.
3. UPSERT new hash into `workspace_invite_secrets`.
4. Return new token + `accept_url`.

**Revoke invite:**
1. UPDATE `workspace_invites` SET `revoked_at = now()` (RLS-gated).
2. Return `{ ok: true }`.

### 6.5 Business Rules

| ID | Rule |
|----|------|
| BR-014 | Invite token is returned exactly once; only SHA-256 hash is stored. |
| BR-015 | Invitee's authenticated email must match the invite's email (case-insensitive). |
| BR-016 | Expired invites show `status: 'expired'` via derived field — not a DB column. |
| BR-017 | Rotate clears all previous lifecycle fields (`accepted_at`, `revoked_at`, `accepted_by_user_id`) and resets `expires_at` to +7 days. |
| BR-018 | MVP does not send email — the `accept_url` is logged to server console. |
| BR-019 | Member status transitions: `invited` → `active` on accept; direct insert as `active` on upsert. |

### 6.6 Edge Cases

| Scenario | Expected Behaviour |
|----------|-------------------|
| Invite acceptance after expiry | 409 `"Invite has expired."` |
| Invite acceptance with wrong email | 403 `"This invite was sent to a different email address."` |
| Invite already accepted (re-accept) | 409 `"Invite has already been accepted."` |
| Invite revoked before acceptance | 409 `"Invite has been revoked."` |
| Invalid token hash (nonexistent) | 404 `"Invite token is invalid."` |
| Non-admin tries to issue invite | RLS reject → 403 |
| Rotate on already-accepted invite | Rows matched — resets it (re-usable for re-invite) |

---

## 7. FR-006 — Personal Access Token (PAT) Management

**Source:** `app/api/v1/tokens/route.ts`, `app/api/v1/tokens/[id]/route.ts`, `lib/api/pat.ts`

### 7.1 Overview

| Property | Value |
|----------|-------|
| Endpoints | `POST /api/v1/tokens`, `GET /api/v1/tokens`, `DELETE /api/v1/tokens/{id}` |
| Auth | Session cookie (cannot use PAT to create PAT — chicken-and-egg) |
| Token Format | `bk_pat_<12-char-prefix>.<secret>` (32 random bytes base64url, ~256 bits entropy) |
| Token Storage | `token_prefix` (12 chars) in `access_tokens`, `SHA-256(secret)` in `access_token_secrets` |
| Revocation | Soft (SET `revoked_at`) — never hard-delete |

### 7.2 Functional Requirement

Allow session-authenticated users to issue scoped PATs for API/CLI access, list their own tokens (without secrets), and soft-revoke tokens. The raw token secret is returned exactly once at creation time and cannot be retrieved later.

### 7.3 Input Specification

**POST /api/v1/tokens:**

| Field | Type | Required | Constraints |
|-------|------|----------|-------------|
| `name` | `string` | No | Min 1, max 80 |
| `scopes` | `string[]` | Yes | Non-empty array, each in `['atc:read','atc:write','run:execute','workspace:admin']` |
| `workspace_id` | `string` | No | UUID format |
| `expires_in_days` | `number` | No | Positive integer, max 365; `null` = never expires |

### 7.4 Validation Rules

```
scopes:           z.array(z.enum(ALLOWED_SCOPES)).min(1)
name:             .min(1).max(80).optional()
workspace_id:     .uuid().optional()
expires_in_days:  .int().positive().max(365).optional()
```

### 7.5 Processing Logic

**Issue token:**
1. Authenticate via session cookie.
2. Parse and validate body.
3. Generate 32 cryptographically random bytes → base64url encode.
4. Extract 12-char `token_prefix` from the encoded secret.
5. `SHA-256(secret)`.
6. Compute `expires_at` from `expires_in_days` (or `null`).
7. Insert row into `access_tokens` via admin client.
8. Insert hash into `access_token_secrets`.
9. Return 201 with full token (`bk_pat_{prefix}.{rest}`) + metadata.

**List tokens:**
1. Authenticate via session cookie.
2. Select from `access_tokens` (RLS enforces `auth.uid() = user_id`).
3. Project all columns except hash-sensitive fields.
4. Return `{ tokens: [...] }`.

**Revoke token:**
1. Authenticate via session cookie.
2. Extract UUID from URL path.
3. UPDATE `access_tokens` SET `revoked_at = now()` WHERE `id = id AND revoked_at IS NULL`.
4. If zero rows → 404 (not found, not owned, or already revoked).
5. Return 204 No Content.

### 7.6 Output Specification

**POST 201:**
```json
{
  "id": "<uuid>",
  "token": "bk_pat_<12-char-prefix>.<secret>",
  "name": "my-cli-key",
  "scopes": ["atc:read", "run:execute"],
  "workspace_id": "<uuid>",
  "expires_at": "2027-01-01T00:00:00Z",
  "created_at": "2026-01-01T00:00:00Z",
  "warning": "Store this token now — it cannot be retrieved later."
}
```

**DELETE:**
HTTP 204, no body.

### 7.7 Business Rules

| ID | Rule |
|----|------|
| BR-020 | PATs are session-authenticated for issuance — a PAT cannot mint another PAT. |
| BR-021 | Token family prefix `bk_pat_` is a public marker for secret-scanning tools (GitHub, GitGuardian). |
| BR-022 | Revocation is soft (`revoked_at` timestamp) — rows stay in the audit trail. Bearer middleware rejects rows where `revoked_at IS NOT NULL`. |
| BR-023 | RLS enforces token ownership: users can only list/revoke their own tokens. |
| BR-024 | `workspace_id` on a PAT scopes its visibility; `null` means all workspaces the user belongs to. |

### 7.8 Edge Cases

| Scenario | Expected Behaviour |
|----------|-------------------|
| Revoke already-revoked token | 404 (WHERE `revoked_at IS NULL` returns zero rows) |
| Revoke another user's token | 404 (RLS — zero rows matched) |
| `expires_in_days` = 0 or negative | Zod rejects (`.positive()`) |
| `expires_in_days` > 365 | Zod rejects (`.max(365)`) |
| Empty scopes array | Zod rejects (`.min(1)`) |
| Invalid scope value (e.g. `user:delete`) | Zod rejects |
| PAT used after expiry | Bearer middleware rejects |

---

## 8. FR-007 — ATC Authoring

**Source:** `app/(app)/projects/[projectSlug]/atcs/[atcId]/page.tsx`, `app/(app)/projects/[projectSlug]/atcs/[atcId]/actions.ts`, `lib/atc-parse.ts`, `lib/supabase/rpc.ts` (`bunkai_save_atc`), `lib/types.ts`

### 8.1 Overview

| Property | Value |
|----------|-------|
| Endpoints | Server Actions + Supabase RPC (no REST API in MVP) |
| Editor | Client-side `AtcEditor` component with markdown steps + YAML assertions |
| Save | `saveAtcAction` server action → `bunkai_save_atc` SECURITY DEFINER RPC (atomic upsert) |
| Search | PostgreSQL tsvector on `title` + `tags` with GIN index and auto-update trigger |

### 8.2 Functional Requirement

Allow users to author Automated Test Cases (ATCs) with a project-unique slug, title, test layer classification, ordered steps (with optional input/expected data), ordered assertions, M:N anchoring to acceptance criteria, and tags. The save is atomic via a database RPC that upserts the ATC row, replaces all steps/assertions, and resyncs the AC anchor table in a single transaction.

### 8.3 Entity Model

**ATC** (`atcs` table):

| Field | Type | Notes |
|-------|------|-------|
| `id` | `uuid` | Primary key |
| `project_id` | `uuid` | FK → `projects` |
| `module_id` | `uuid` | FK → `modules` |
| `user_story_id` | `uuid` | FK → `user_stories` |
| `slug` | `string` | Project-unique identifier |
| `title` | `string` | Human-readable name |
| `layer` | `'UI' \| 'API' \| 'Unit'` | Test layer classification |
| `version` | `number` | Auto-incremented on each save |
| `status` | `'unrun' \| 'running' \| 'pass' \| 'fail' \| 'blocked' \| 'skipped'` | Execution status (see §11 State Machines) |
| `tags` | `string[]` | PostgreSQL text array |
| `created_at` | `timestamp` | |
| `updated_at` | `timestamp` | |

**ATC Step** (`atc_steps` table):

| Field | Type | Notes |
|-------|------|-------|
| `id` | `uuid` | |
| `atc_id` | `uuid` | FK → `atcs` |
| `position` | `number` | Ordinal (1-based) |
| `content` | `string` | Step description |
| `input_data` | `string?` | Optional test input |
| `expected` | `string?` | Optional expected result |

**ATC Assertion** (`atc_assertions` table):

| Field | Type | Notes |
|-------|------|-------|
| `id` | `uuid` | |
| `atc_id` | `uuid` | FK → `atcs` |
| `position` | `number` | Ordinal |
| `content` | `string` | Assertion description |

**ATC-AC Anchor** (`atc_acceptance_criteria` table):

| Field | Type | Notes |
|-------|------|-------|
| `atc_id` | `uuid` | Composite PK |
| `acceptance_criterion_id` | `uuid` | Composite PK |

### 8.4 Step Markdown Format

```
01. Navigate to login page
    input: { "url": "/login" }
    expected: Login form is visible

02. Enter credentials and submit
    input: { "email": "test@example.com", "password": "secret" }
    expected: Redirected to dashboard
```

Parsed by `parseStepsMarkdown()` in `lib/atc-parse.ts`:
- Steps are numbered (`\d+\.`)
- Sub-fields indented: `input:` and `expected:` prefixes
- Continuation lines appended to the current step's content

### 8.5 Assertion YAML Format

```
- User sees the dashboard title
- Navigation sidebar is visible with 3 items
- User avatar displays in the header
```

Parsed by `parseAssertionsYaml()` in `lib/atc-parse.ts`: bullet list (`- content`).

### 8.6 Processing Logic (Save)

1. Client-side validation: `userStoryId` required, `acIds` non-empty, `title` non-empty.
2. Parse steps markdown → `ParsedStep[]`.
3. Parse assertions YAML → `ParsedAssertion[]`.
4. Call `bunkai_save_atc` RPC with `p_atc_id`, `p_title`, `p_layer`, `p_tags`, `p_user_story_id`, `p_steps` (JSON), `p_assertions` (JSON), `p_ac_ids`.
5. RPC (SECURITY DEFINER):
   - Upsert `atcs` row (match on `id`).
   - DELETE all existing steps → INSERT new ones.
   - DELETE all existing assertions → INSERT new ones.
   - DELETE all existing AC anchors → INSERT new ones.
6. Revalidate Next.js cache paths.
7. Return `{ ok: true }` or `{ ok: false, error: "..." }`.

### 8.7 Business Rules

| ID | Rule |
|----|------|
| BR-025 | ATC save is atomic — the RPC replaces all child rows (steps, assertions, AC anchors) in one transaction. |
| BR-026 | Each ATC must be bound to exactly one user story (`userStoryId` required). |
| BR-027 | Each ATC must anchor to at least one acceptance criterion (`acIds` non-empty). |
| BR-028 | Full-text search on `title` + `tags` uses PostgreSQL tsvector with GIN index, auto-updated via database trigger. |
| BR-029 | `version` auto-increments on each save (handled by RPC). |

### 8.8 Edge Cases

| Scenario | Expected Behaviour |
|----------|-------------------|
| Save with empty title | Client rejects: `"Title is required."` |
| Save with no user story bound | Client rejects: `"Bind to a user story before saving."` |
| Save with zero AC anchors | Client rejects: `"Bind at least one acceptance criterion."` |
| Empty steps markdown | Parses to single empty step `"01. "` placeholder |
| Empty assertions YAML | Parses to `['- ']` placeholder |
| Malformed step content (no numbers) | Steps parser produces no steps |
| RPC fails mid-transaction | All changes rolled back (PostgreSQL transaction) |
| Concurrent saves on same ATC | Last write wins (no optimistic locking in MVP) |

---

## 9. FR-008 — Module Tree Organization

**Source:** `lib/tree.ts` (`buildModuleTree`), `lib/types.ts` (`ModuleTreeNode`)

### 9.1 Overview

| Property | Value |
|----------|-------|
| Implementation | Pure TypeScript function `buildModuleTree()` |
| Hierarchy | Modules → User Stories → Acceptance Criteria → ATCs (ACs anchored via `atc_acceptance_criteria`) |
| Max Depth | 6 levels (CHECK constraint on `modules` table) |
| Uniqueness | `path` field unique within project |

### 9.2 Functional Requirement

Organize test artifacts hierarchically: modules can be nested (self-referential via `parent_module_id`, max depth 6), each module contains user stories, each story contains acceptance criteria and ATCs. The tree is built client-side/server-side from flat query results via `buildModuleTree()` — a pure function with no I/O dependencies.

### 9.3 Entity Model

**Module** (`modules` table):

| Field | Type | Notes |
|-------|------|-------|
| `id` | `uuid` | |
| `project_id` | `uuid` | FK → `projects` |
| `parent_module_id` | `uuid?` | Self-referential FK; `null` = root |
| `path` | `string` | Dot-separated ancestor chain, e.g. `auth.login.oauth` |
| `name` | `string` | Display name |
| `position` | `number` | Sort ordinal within parent |

**User Story** (`user_stories` table):

| Field | Type | Notes |
|-------|------|-------|
| `id` | `uuid` | |
| `module_id` | `uuid` | FK → `modules` |
| `title` | `string` | |
| `description` | `string?` | |
| `external_id` | `string?` | Jira/issue tracker key |
| `external_url` | `string?` | Deep link to external issue |

**Acceptance Criterion** (`acceptance_criteria` table):

| Field | Type | Notes |
|-------|------|-------|
| `id` | `uuid` | |
| `user_story_id` | `uuid` | FK → `user_stories` |
| `title` | `string` | |
| `description` | `string?` | |
| `position` | `number` | Sort ordinal within story |

### 9.4 Tree Algorithm

The `buildModuleTree()` function (`lib/tree.ts`):

1. Build `Map<moduleId, ModuleTreeNode>` from flat module list.
2. Group stories by `module_id` → enrich with children (ACs and ATCs).
3. Group ACs by `user_story_id`.
4. Group ATCs by `user_story_id` and `module_id`.
5. Attach stories and ATCs to their parent module node.
6. Build parent-child links via `parent_module_id`.
7. Sort children by `position` at every level (recursive).

### 9.5 Business Rules

| ID | Rule |
|----|------|
| BR-030 | Max module nesting depth is 6 (CHECK constraint on `modules`). |
| BR-031 | `path` must be unique within a project (enforced by unique index). |
| BR-032 | `buildModuleTree` is pure — no I/O. Callers hydrate flat arrays from Supabase first. |
| BR-033 | Node ordering is position-based at every level (modules, stories, ACs). |

### 9.6 Edge Cases

| Scenario | Expected Behaviour |
|----------|-------------------|
| No modules exist | `buildModuleTree` returns `[]` |
| Orphaned child (parent_module_id pointing to non-existent module) | Node not attached to any tree root — silent omission |
| Circular references (A.parent=B, B.parent=A) | NodeMap lookup for parent succeeds; tree output is logically broken (no guard in MVP) |
| Depth > 6 attempted | Database CHECK constraint rejects the insert/update |
| Stories with no ACs | `acceptance_criteria: []` in the enriched story |
| Modules with no stories and no ATCs | Empty `user_stories: []`, `atcs: []` |

---

## 10. FR-009 — User Introspection

**Source:** `app/api/v1/me/route.ts`, `lib/api/auth.ts` (`requireAuth`)

### 10.1 Overview

| Property | Value |
|----------|-------|
| Endpoint | `GET /api/v1/me` |
| Auth | Cookie session OR Bearer PAT |
| Caching | `export const dynamic = 'force-dynamic'` — never cached |
| Response | Principal identity, workspaces, active workspace, auth source + scopes |

### 10.2 Functional Requirement

Return the authenticated user's identity, their workspace memberships, the currently active workspace, and the authentication method used (cookie vs. bearer with PAT scopes). The response adapts to the auth source: cookie callers use RLS-filtered selects; bearer callers use admin client with manual membership joins.

### 10.3 Input Specification

None — GET with no body. Auth via cookie or `Authorization: Bearer bk_pat_...` header.

### 10.4 Processing Logic

1. Call `requireAuth(request)` to determine auth source, userId, scopes, optional workspaceId.
2. If `auth.source === 'cookie'`:
   - Select all `workspaces` via session-scoped client (RLS filtered).
3. If `auth.source === 'bearer'`:
   - Join `workspace_members` (status = active) → `workspaces!inner` via admin client.
4. Resolve `activeWorkspaceId`:
   - Cookie: read `bk_active_ws` cookie; fallback to oldest workspace.
   - Bearer: use `auth.workspaceId` from token; fallback to oldest workspace.
5. Resolve email:
   - Cookie: from `supabase.auth.getUser()`.
   - Bearer: best-effort via `admin.auth.admin.getUserById(auth.userId)`. Swallow errors, return `null`.
6. Return structured response.

### 10.5 Output Specification

```json
{
  "user": { "id": "<uuid>", "email": "user@example.com" },
  "workspaces": [
    { "id": "<uuid>", "slug": "my-ws", "name": "My Workspace", "plan": "community", "owner_user_id": "<uuid>", "created_at": "..." }
  ],
  "active_workspace_id": "<uuid>",
  "auth": { "source": "cookie", "scopes": null }
}
```

For bearer callers, `auth.scopes` contains the PAT scope list. For cookie callers, `scopes` is `null`.

### 10.6 Business Rules

| ID | Rule |
|----|------|
| BR-034 | Bearer callers resolve email best-effort via admin API; failure does not break the response. |
| BR-035 | Active workspace resolution: cookie value is validated against member workspaces (no blind trust). |
| BR-036 | Workspace list for bearer callers is filtered to `status = 'active'` memberships only. |
| BR-037 | Response is never cached (`dynamic = 'force-dynamic'`). |

### 10.7 Edge Cases

| Scenario | Expected Behaviour |
|----------|-------------------|
| No auth header or cookie | 401 `unauthorized` (via `requireAuth`) |
| Expired PAT | 401 (bearer middleware rejects) |
| `bk_active_ws` cookie points to non-member workspace | Falls back to oldest workspace |
| User belongs to zero workspaces | `workspaces: []`, `active_workspace_id: null` |
| Admin API email resolution fails (bearer) | `email: null` — response still succeeds |
| Revoked PAT | 401 (bearer middleware rejects `revoked_at IS NOT NULL`) |

---

## 11. FR-010 — Active Workspace Switching

**Source:** `app/api/v1/me/active-workspace/route.ts`, `lib/api/workspace-cookie.ts`

### 11.1 Overview

| Property | Value |
|----------|-------|
| Endpoint | `POST /api/v1/me/active-workspace` |
| Auth | Session cookie |
| Cookie | `bk_active_ws` — httpOnly, SameSite=Lax, 90-day maxAge, path=/ |
| Security | Membership enforced — non-members get 403 |

### 11.2 Functional Requirement

Allow the authenticated user to switch their active workspace context. The selection is persisted as an httpOnly cookie (`bk_active_ws`) that subsequent server-side requests consult. The cookie is a soft preference — it does not touch the Supabase JWT.

### 11.3 Input Specification

| Field | Type | Required | Constraints |
|-------|------|----------|-------------|
| `workspace_id` | `string` | Yes | UUID format |

### 11.4 Processing Logic

1. Authenticate via `supabase.auth.getUser()`; 401 if not signed in.
2. Parse and validate body.
3. Verify membership: `supabase.from('workspaces').select('id').eq('id', workspace_id).maybeSingle()` via RLS-scoped client.
4. If no row → 403 `"You are not a member of that workspace."`.
5. Set `bk_active_ws` cookie on response with `{ httpOnly: true, sameSite: 'lax', secure: (prod), path: '/', maxAge: 90 days }`.
6. Return `{ ok: true, active_workspace_id: workspace_id }`.

### 11.5 Output Specification

```json
{ "ok": true, "active_workspace_id": "<uuid>" }
```

### 11.6 Business Rules

| ID | Rule |
|----|------|
| BR-038 | Active workspace cookie is separate from the Supabase auth cookie — switching workspaces never touches the JWT. |
| BR-039 | Cookie is `secure` only in production (`NODE_ENV === 'production'`) — allows local HTTP dev. |
| BR-040 | Cookie is SameSite=Lax — sent on top-level navigations but not cross-origin subrequests. |
| BR-041 | Membership is verified server-side via RLS — the client cannot spoof a workspace it doesn't belong to. |

### 11.7 Edge Cases

| Scenario | Expected Behaviour |
|----------|-------------------|
| `workspace_id` is not a valid UUID | 400 `bad_request` |
| `workspace_id` belongs to another user's workspace | 403 (RLS returns zero rows) |
| `workspace_id` does not exist | 403 (RLS returns zero rows) |
| Not signed in | 401 |
| Cookie already set for a different workspace | Overwritten with new value |
| Set to same workspace (no-op) | 200 — cookie refreshed with new maxAge |

---

## 12. State Machines

### 12.1 ATC Execution Status

```mermaid
stateDiagram-v2
    [*] --> unrun : created
    unrun --> running : execute
    unrun --> skipped : skip
    running --> pass : assertions pass
    running --> fail : assertions fail
    running --> blocked : precondition unmet
    pass --> running : re-execute
    fail --> running : re-execute
    blocked --> running : re-execute
    skipped --> running : re-execute
    skipped --> unrun : reset
```

**Transition table:**

| From | To | Trigger | Notes |
|------|----|---------|-------|
| `unrun` | `running` | `execute` | Test execution starts |
| `unrun` | `skipped` | `skip` | Manual skip (not runnable) |
| `running` | `pass` | All assertions resolve successfully | |
| `running` | `fail` | At least one assertion fails | |
| `running` | `blocked` | Precondition not met (env/data/ dependency) | |
| `pass` | `running` | `re-execute` | Retest after changes |
| `fail` | `running` | `re-execute` | Retest after fix |
| `blocked` | `running` | `re-execute` | Retest after unblocking |
| `skipped` | `running` | `re-execute` | Promote from skipped |
| `skipped` | `unrun` | `reset` | Reset to clean state |

### 12.2 Workspace Member Status

```mermaid
stateDiagram-v2
    [*] --> invited : invite issued
    invited --> active : accept invite
    invited --> expired : 7-day expiry
    invited --> revoked : admin revokes
    active --> suspended : admin suspends
    suspended --> active : admin reinstates
    expired --> invited : rotate token
    revoked --> invited : rotate token
```

**Transition table:**

| From | To | Trigger | Notes |
|------|----|---------|-------|
| `invited` | `active` | Invite accepted (POST /api/v1/invites/accept) | Upsert into `workspace_members` |
| `invited` | `expired` | 7 days elapsed since `created_at` | Derived status; no DB column |
| `invited` | `revoked` | Admin calls DELETE on invite | Sets `revoked_at` |
| `active` | `suspended` | Admin action | `workspace_members.status = 'suspended'` |
| `suspended` | `active` | Admin reinstates | `workspace_members.status = 'active'` |
| `expired` | `invited` | Admin rotates token | Clears `revoked_at`, resets `expires_at` |
| `revoked` | `invited` | Admin rotates token | Clears `revoked_at`, resets `expires_at` |

### 12.3 PAT Lifecycle

```mermaid
stateDiagram-v2
    [*] --> active : mint (POST /tokens)
    active --> revoked : DELETE /tokens/:id
    active --> expired : expires_at < now()
```

**Transition table:**

| From | To | Trigger | Notes |
|------|----|---------|-------|
| `active` | `revoked` | User calls DELETE | Soft-revoke: `revoked_at = now()` |
| `active` | `expired` | `expires_at` timestamp passes | Checked at bearer middleware level |
| `revoked` | (terminal) | Irreversible | Token row preserved for audit |
| `expired` | (terminal) | Irreversible | Token row preserved for audit |

---

## 13. Business Rules Summary

| ID | FR | Rule |
|----|----|------|
| BR-001 | FR-001 | Magic-link response always `{ ok: true }` — no user enumeration |
| BR-002 | FR-001 | Audit rows are best-effort; must not break user response |
| BR-003 | FR-001 | `next` redirect validated again at `/auth/callback` (open-redirect guard) |
| BR-004 | FR-002 | Sign-in failure uniform 401 — no existence leak |
| BR-005 | FR-002 | PAT token shown once; DB stores only SHA-256 |
| BR-006 | FR-002 | Session cookies set on sign-in response |
| BR-007 | FR-003 | Email confirmation forced `true` via admin API |
| BR-008 | FR-003 | Duplicate email → 409; caller should use signin |
| BR-009 | FR-003 | Post-creation sign-in failure → 500 (orphan account) |
| BR-010 | FR-004 | Workspace creation atomic via SECURITY DEFINER RPC |
| BR-011 | FR-004 | Only owner can rename workspace (RLS) |
| BR-012 | FR-004 | Bearer listing uses explicit membership join |
| BR-013 | FR-004 | Slug must not shadow Next.js routes |
| BR-014 | FR-005 | Invite token shown once; only hash stored |
| BR-015 | FR-005 | Invitee email must match invite email (case-insensitive) |
| BR-016 | FR-005 | Invite status derived from timestamps, not a DB column |
| BR-017 | FR-005 | Rotate clears lifecycle fields, resets expiry to +7 days |
| BR-018 | FR-005 | MVP: no email; URL logged to console |
| BR-019 | FR-005 | Member transitions: `invited` → `active` on accept |
| BR-020 | FR-006 | PAT issuance requires session cookie |
| BR-021 | FR-006 | `bk_pat_` prefix for secret scanning |
| BR-022 | FR-006 | Soft revocation; rows never hard-deleted |
| BR-023 | FR-006 | RLS enforces PAT ownership |
| BR-024 | FR-006 | `workspace_id` scopes PAT visibility |
| BR-025 | FR-007 | ATC save is atomic RPC (upsert ATC + replace children) |
| BR-026 | FR-007 | ATC must bind to exactly one user story |
| BR-027 | FR-007 | ATC must anchor to >=1 acceptance criterion |
| BR-028 | FR-007 | Full-text search via PostgreSQL tsvector + GIN + trigger |
| BR-029 | FR-007 | `version` auto-increments on each save |
| BR-030 | FR-008 | Max module depth = 6 (CHECK constraint) |
| BR-031 | FR-008 | Module `path` unique within project |
| BR-032 | FR-008 | `buildModuleTree` is pure — no I/O |
| BR-033 | FR-008 | Position-based ordering at every level |
| BR-034 | FR-009 | Bearer email resolution best-effort |
| BR-035 | FR-009 | Active workspace cookie validated against memberships |
| BR-036 | FR-009 | Bearer workspace list filtered to active memberships |
| BR-037 | FR-009 | `/api/v1/me` never cached |
| BR-038 | FR-010 | Active workspace cookie separate from Supabase JWT |
| BR-039 | FR-010 | Cookie `secure` only in production |
| BR-040 | FR-010 | Cookie SameSite=Lax |
| BR-041 | FR-010 | Membership verified server-side via RLS |

---

## 14. Validation Rules Catalog

### 14.1 Auth — Magic Link

| Entity | Field | Rule | Error Message |
|--------|-------|------|---------------|
| Body | `email` | `string.email().max(254)` | "Invalid email" / "String must contain at most 254 character(s)" |
| Body | `next` | `min(1)`, starts with `/`, not `//` | "next must be a root-relative path (e.g. /projects)" |
| Body | (raw) | Valid JSON | "Request body must be valid JSON." |

### 14.2 Auth — Sign-In

| Entity | Field | Rule | Error Message |
|--------|-------|------|---------------|
| Body | `email` | `string.email().max(254)` | (Zod default) |
| Body | `password` | `string.min(6).max(128)` | (Zod default) |
| Body | `pat_name` | `string.min(1).max(80).optional()` | (Zod default) |
| Body | `pat_scopes` | `array.enum([atc:read, atc:write, run:execute, workspace:admin])` | (Zod default) |
| Body | `pat_expires_in_days` | `number.int().positive().max(365).optional()` | (Zod default) |
| Credentials | email+password | Supabase GoTrue verification | "Invalid email or password." (401) |

### 14.3 Auth — Sign-Up

| Entity | Field | Rule | Error Message |
|--------|-------|------|---------------|
| Body | `email` | `string.email().max(254)` | (Zod default) |
| Body | `password` | `string.min(6).max(128)` | (Zod default) |
| Email | uniqueness | Supabase `auth.users` unique constraint | "A user with email X already exists." (409) |

### 14.4 Workspace

| Entity | Field | Rule | Error Message |
|--------|-------|------|---------------|
| Body | `name` | `string.trim().min(1).max(80)` | (Zod default) |
| Body | `slug` | `string.min(3).max(40)`, regex `^[a-z0-9][a-z0-9-]{1,38}[a-z0-9]$` | "Slug must be lowercase letters/digits/hyphens, 3-40 chars, no edge hyphen." |
| Body | `slug` | Not in reserved set | "Slug is reserved." |
| DB | `slug` | UNIQUE | "Slug \"X\" is already taken." (409) |
| Path | `id` | UUID | "Workspace id must be a UUID." (400) |
| Body | `name` (PATCH) | `string.trim().min(1).max(80)` | (Zod default) |
| Auth | session | Signed in | "You must be signed in." (401) |
| RBAC | PATCH | Owner only (RLS) | "You do not have permission to update this workspace." (403) |

### 14.5 Invites

| Entity | Field | Rule | Error Message |
|--------|-------|------|---------------|
| Body | `email` | `string.email().max(254)` | (Zod default) |
| Body | `role` | `enum(viewer, member, admin)` | (Zod default) |
| Body | `token` | `string.min(8).max(256)` | (Zod default) |
| Token | hash | SHA-256 lookup in `workspace_invite_secrets` | "Invite token is invalid." (404) |
| Invite | `revoked_at` | NULL | "Invite has been revoked." (409) |
| Invite | `accepted_at` | NULL | "Invite has already been accepted." (409) |
| Invite | `expires_at` | > now() | "Invite has expired." (409) |
| Invite | `email` | Case-insensitive match caller email | "This invite was sent to a different email address." (403) |
| Path | `workspaceId` | UUID | "Workspace id must be a UUID." (400) |
| Path | `inviteId` | UUID | "workspace id and invite id must be UUIDs." (400) |

### 14.6 PAT

| Entity | Field | Rule | Error Message |
|--------|-------|------|---------------|
| Body | `name` | `string.min(1).max(80).optional()` | (Zod default) |
| Body | `scopes` | `array.enum(atc:read, atc:write, run:execute, workspace:admin).min(1)` | (Zod default) |
| Body | `workspace_id` | `string.uuid().optional()` | (Zod default) |
| Body | `expires_in_days` | `number.int().positive().max(365).optional()` | (Zod default) |
| Path | `id` | UUID | (Zod default) |
| DB | `id` + `revoked_at IS NULL` | Owned by user (RLS) | "Token not found or already revoked." (404) |

### 14.7 ATC

| Entity | Field | Rule | Error Message |
|--------|-------|------|---------------|
| Action | `title` | Non-empty | "Title is required." |
| Action | `userStoryId` | Non-empty | "Bind to a user story before saving." |
| Action | `acIds` | Array non-empty | "Bind at least one acceptance criterion." |
| DB | `slug` | Project-unique (handled by RPC/DB constraint) | (DB error) |
| DB | `layer` | `'UI' \| 'API' \| 'Unit'` | (Zod/enum validation) |

### 14.8 Module Tree

| Entity | Field | Rule | Error Message |
|--------|-------|------|---------------|
| DB | `path` | UNIQUE within project | (DB constraint violation) |
| DB | depth | <= 6 (CHECK constraint on `parent_module_id` recursion) | (DB constraint violation) |

### 14.9 Active Workspace

| Entity | Field | Rule | Error Message |
|--------|-------|------|---------------|
| Body | `workspace_id` | `string.uuid()` | (Zod default) |
| Auth | session | Signed in | "You must be signed in." (401) |
| Member | membership | Caller is member of workspace (RLS) | "You are not a member of that workspace." (403) |

---

## 15. Discovery Gaps

The following items were identified during code review but could not be fully specified from source alone — they require product/DBA/architecture input:

| # | Gap | Impact | Suggested Resolution |
|---|-----|--------|---------------------|
| GAP-001 | `bunkai_bootstrap_workspace` RPC source not in application code (lives in Supabase migration). Full transactional scope unknown. | FR-004 | Review migration file `supabase/migrations/` for exact RPC body. |
| GAP-002 | `bunkai_save_atc` RPC source not in application code. Exact query for slug uniqueness and version increment unknown. | FR-007 | Review migration file; validate that slug uniqueness is enforced within the RPC transaction. |
| GAP-003 | Rate-limiting on magic-link endpoint relies entirely on upstream GoTrue. No application-level rate limit exists (code comment: "Phase F adds a real rate-limit middleware"). | FR-001 | Implement middleware-level rate limiting to prevent GoTrue external dependency from being the sole guard. |
| GAP-004 | PAT bearer middleware — exact token parsing and validation logic lives in a middleware file not reviewed. Token family prefix parsing (`bk_pat_`) and SHA-256 comparison logic unknown. | FR-006, FR-009 | Review `middleware.ts` or `lib/api/auth.ts` for `requireAuth` implementation. |
| GAP-005 | Invite token generation (`generateInviteToken`, `hashInviteToken`) in `lib/api/invite-tokens.ts` — entropy source and hash algorithm not reviewed. | FR-005 | Review the file; confirm `crypto.getRandomValues` for random generation and SHA-256 for hashing. |
| GAP-006 | Full-text search trigger on `atcs` table — the PostgreSQL function that updates tsvector is in migration files, not application code. | FR-007 | Review migration to confirm GIN index and trigger are correctly defined. |
| GAP-007 | Module depth CHECK constraint — exact SQL for validating max depth 6 is in migration files, not application code. | FR-008 | Review migration; confirm constraint prevents insert beyond depth 6 without false positives. |
| GAP-008 | Workspace `plan` field (community/cloud/enterprise) — no endpoints exist to change plan. Unknown if this is a stub or if plan changes happen via external billing integration. | FR-004 | Clarify with product: is `plan` a UI-only display field or does it gate feature flags? |
| GAP-009 | No DELETE endpoint for workspaces. Unknown if this is intentional (soft-delete planned) or not yet implemented. | FR-004 | Confirm product decision: soft-delete with `deleted_at` or permanent removal. |
| GAP-010 | `generateInviteToken` entropy source not confirmed in reviewed code (imported from `@lib/api/invite-tokens` but file not read). | FR-005 | Review `lib/api/invite-tokens.ts` for the actual implementation. |
| GAP-011 | ATC editor handles slug editing but the RPC mechanism for slug updates is unclear — does the RPC reject slug changes if the new slug collides? | FR-007 | Test or review RPC: is slug editable after creation? |

---

## 16. QA Relevance — Test Case Derivation

### 16.1 Per-FR Test Themes

| FR | Test Domain | Key Test Scenarios |
|----|------------|-------------------|
| FR-001 | Auth — Magic Link | Valid email → 200 + audit row created; invalid email format → 400; non-email string → 400; empty body → 400; GoTrue 429 → 429 rate_limited; `next` with absolute URL → 400; `next` with `//` → 400; missing `next` → defaults to `/projects`; audit failure doesn't break response |
| FR-002 | Auth — Sign-In | Valid credentials → 200 + session + PAT; wrong password → 401 (uniform); non-existent email → 401 (uniform); short password → 400; expired PAT requested → PAT issued with expiry; default PAT scopes → all 4; custom scopes → subset honoured |
| FR-003 | Auth — Sign-Up | New email → 201 + session + PAT; duplicate email → 409; invalid email → 400; short password → 400; duplicate email case-insensitive → 409; admin API failures → 500 |
| FR-004 | Workspace | Create with valid name+slug → 201; reserved slug → 400; duplicate slug → 409; slug with edge hyphens → 400; GET list (cookie) → only own workspaces; GET list (bearer) → only active memberships; GET single → 200/404; PATCH (owner) → 200; PATCH (non-owner) → 403; invalid UUID → 400 |
| FR-005 | Invites | Issue invite (admin) → 201; issue invite (member) → 403; accept with valid token → 200 + membership; accept expired → 409; accept revoked → 409; accept wrong email → 403; rotate token → 200 + new URL; revoke → 200; list invites → status derived correctly |
| FR-006 | PAT | Issue PAT → 201 + token shown once; list PATs → only own tokens; revoke PAT → 204; revoke already-revoked → 404; revoke other user's → 404 (RLS); token used after revoke → 401; expired token → 401; invalid scope → 400; empty scopes → 400; expires_in_days > 365 → 400; PAT cannot create another PAT |
| FR-007 | ATC | Save with valid data → ok; save without title → error; save without user story → error; save without AC anchors → error; slug uniqueness across project; version increments on save; steps parse correctly (input/expected extraction); assertions parse correctly; concurrent saves (last write wins) |
| FR-008 | Module Tree | Empty modules → `[]`; single root → flat tree; nested tree → correct parent-child; depth 6 → valid; depth 7 → DB rejects; position ordering preserved; stories grouped under correct module; ACs grouped under correct story |
| FR-009 | Me | Cookie auth → full response with email; bearer auth → workspace_id from token; zero workspaces → null active; invalid cookie → 401; expired PAT → 401; revoked PAT → 401; best-effort email for bearer |
| FR-010 | Active WS | Set valid workspace → 200 + cookie; set non-member workspace → 403; set invalid UUID → 400; not signed in → 401; cookie set with correct flags (httpOnly, sameSite, path, maxAge); cookie read by `/api/v1/me` on next request |

### 16.2 Boundary Value Analysis

| Field | Boundary | Test Values |
|-------|----------|-------------|
| `email` (FR-001/002/003) | Max 254 chars | 254-char email → valid; 255-char email → 400 |
| `password` (FR-002/003) | Min 6, Max 128 | 5-char → 400; 6-char → valid; 128-char → valid; 129-char → 400 |
| `slug` (FR-004) | Min 3, Max 40 | 2-char → 400; 3-char → valid; 40-char → valid; 41-char → 400 |
| `slug` (FR-004) | Regex edges | `a-b` → valid; `-ab` → 400; `ab-` → 400; `AB` → 400 (uppercase) |
| `pat_name` (FR-006) | Max 80 | 80-char → valid; 81-char → 400; 0-char → 400 |
| `expires_in_days` (FR-006) | Max 365, min 1 | 0 → 400; 1 → valid; 365 → valid; 366 → 400 |
| `scopes` (FR-006) | Min 1 item | `[]` → 400; `['atc:read']` → valid |
| `role` (FR-005) | Enum | `'viewer'` → valid; `'member'` → valid; `'admin'` → valid; `'owner'` → 400 (not in invite enum) |
| `token` (FR-005) | Min 8, Max 256 | 7-char → 400; 8-char → valid; 256-char → valid; 257-char → 400 |
| Module depth (FR-008) | Max 6 | depth=6 → valid; depth=7 → DB error |
| `name` (FR-004) | Max 80 | 80-char → valid; 81-char → 400 |

### 16.3 Security Test Vectors

| Vector | FRs Affected | Test |
|--------|-------------|------|
| User enumeration via magic-link | FR-001 | Confirm different emails return identical responses (timing, body, headers) |
| User enumeration via sign-in | FR-002 | Confirm wrong password vs. non-existent email produce identical 401 responses |
| Open redirect via `next` | FR-001 | Confirm `//evil.com`, `https://evil.com`, `/\evil.com` all rejected |
| PAT privilege escalation | FR-006 | Confirm scoped PAT cannot perform operations outside its scopes |
| PAT cross-user access | FR-006 | Confirm PAT for user A cannot access user B's workspaces/tokens |
| Invite token brute-force | FR-005 | Confirm SHA-256 preimage resistance makes token guessing infeasible |
| Workspace slug shadowing | FR-004 | Confirm reserved slugs cannot be registered |
| Cookie tampering (active workspace) | FR-010 | Confirm cookie value is validated against actual membership |
| RLS bypass via bearer | FR-004, FR-009 | Confirm bearer workspace listing manually joins `workspace_members` |
| Email case-sensitivity bypass | FR-005 | Confirm `User@Example.com` matches invite for `user@example.com` |

### 16.4 Integration Test Chains

1. **Full Auth Flow:** Sign-up → Sign-out (if exists) → Magic-link → Sign-in → PAT issuance → Use PAT to call `/api/v1/me` → Revoke PAT → Confirm PAT no longer works.
2. **Workspace Lifecycle:** Create workspace → List workspaces (verify ownership) → Rename → Issue invite → Accept invite (as second user) → List invites (verify status) → Revoke invite → Confirm expired status.
3. **ATC Authoring Pipeline:** Create module → Create user story → Define ACs → Create ATC → Save with steps/assertions/AC anchors → Edit ATC → Confirm version increment → Search ATC by title/tag.

---

*Generated from source code analysis of `upex-bunkai-tms`. Last updated: 2026-07-16.*
