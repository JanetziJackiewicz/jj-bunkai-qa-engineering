# Business API Map — Bunkai TMS

> Last verified against OpenAPI on 2026-07-16

## 1. Executive Summary

Bunkai's API lets QE teams and automation agents operate a multi-tenant test management system without touching the browser. A QA engineer logs in via magic link, creates a workspace, and manages projects entirely through the web UI — all backed by the same API routes that CLI tools and CI pipelines use headlessly. The API's core innovation is that it collapses auth bootstrapping into a single call: `POST /api/v1/auth/signin` returns both a Supabase session and a freshly-minted Personal Access Token, so a CI runner goes from "zero access" to "authenticated client with scoped permissions" in one round trip.

Every data mutation is protected by a dual-mode auth layer that checks Bearer PAT first, then falls back to the Supabase session cookie. The PAT carries scopes (`atc:read`, `atc:write`, `run:execute`, `workspace:admin`); the cookie session is unscoped because Row-Level Security on all 20 database tables is the ultimate gate. Secret material — token hashes, invite tokens, magic-link OTPs — lives in sibling tables that are invisible to every role except `service_role`, so QE inspector accounts can query operational data without ever touching credentials.

The API surfaces 15 endpoints across five domains — Health, Auth, Identity, Workspaces, and Tokens/Invites — all wrapped in a canonical error envelope with machine-readable codes. POST endpoints are idempotent via the `Idempotency-Key` header, so a CI retry on a network blip does not create duplicate workspaces or mint duplicate tokens. The OpenAPI 3.1 spec at `/api/openapi` is the single source of truth for request/response shapes; this document is the narrative that explains **why** each call exists and **what business flow** it enables.

---

## 2. Permission & Auth Model

### 2.1 Auth Tier Table

Bunkai has three effective auth tiers — the third is a degenerate "no auth" tier for public probes and auth bootstrap:

| Tier | Who it applies to | How to acquire | Where enforced (code path) |
|---|---|---|---|
| **Bearer PAT** | CLI tools, CI pipelines, AI agents | `POST /api/v1/auth/signin` (password login) or `POST /api/v1/tokens` (minted from a cookie session) | `lib/api/middleware/bearer.ts` — prefix index lookup → SHA-256 compare → scope check → `requireAuth()` in `lib/api/auth.ts` checks Bearer first |
| **Cookie session** | Browser users (web app) | Magic-link OTP via `POST /api/v1/auth/magic-link` → Supabase callback → session cookie | `lib/api/auth.ts` — falls back to `supabase.auth.getUser()` when no `Authorization` header is present. `middleware.ts` guards SSR routes. |
| **Public (no auth)** | Health probes, docs browsers, auth bootstrap callers | None — just send the request | Three endpoints: `GET /api/v1/health`, `POST /api/v1/auth/magic-link`, `GET /api/v1` (version discovery). Rate-limiting via Supabase's OTP throttle (4/hour/email on free tier). |

### 2.2 Bearer PAT Token Flow

```
+------------------+     +--------------------+     +---------------------+     +----------------------+
| Client sends     |     | requireAuth() in    |     | requireBearerToken() |     | createAdminClient()  |
| Authorization:   |---->| lib/api/auth.ts     |---->| in bearer.ts         |---->| (service_role)       |
| Bearer bk_pat_*  |     | checks for Bearer   |     | parses prefix+secret |     | queries access_tokens |
+------------------+     +--------------------+     +---------------------+     +----------------------+
                                                                                         |
                                                                                         v
+------------------+     +--------------------+     +---------------------+     +----------------------+
| return context:  |     | touchLastUsed()    |     | iterate candidates: |     | access_token_secrets |
| userId, scopes,  |<----| fire-and-forget    |<----| SHA256 match?       |<----| (service_role)       |
| tokenId,         |     | (never blocks auth)|     | revoked? expired?   |     | fetch hash per token |
| workspaceId      |     +--------------------+     +---------------------+     +----------------------+
+------------------+
```

**Design notes**:
- Token format: `bk_pat_<12-char-prefix>.<remainder>`. The prefix enables O(1) index lookup on `access_tokens.token_prefix`; the dot is a visual separator only — the full concatenated secret (`prefix + remainder`) is SHA-256'd for verification.
- All failure branches collapse to a uniform `ApiError('unauthorized')` with HTTP 401. The caller cannot distinguish "unknown prefix" from "revoked" from "hash mismatch" — standard auth-side-channel defense.
- `last_used_at` update is fire-and-forget: if the write to `access_tokens` fails, the request still succeeds. Auth must not depend on audit-log availability.
- Cookie sessions are unscoped (empty `scopes` array). Endpoints that gate by scope call `requireScopeOrCookie()` which passes cookie sessions through — the browser user is the principal; RLS is the constraint.

### 2.3 Magic-Link Session Flow

```
+------------------+     +--------------------+     +---------------------+     +----------------------+
| User enters email |    | POST /api/v1/auth/  |    | Supabase Auth        |     | Resend (configured,  |
| on /login page   |--->| magic-link          |--->| signInWithOtp()      |--->| not active in MVP)   |
|                  |     | { email, next? }    |     | generates OTP        |     | or manual link share |
+------------------+     +--------------------+     +---------------------+     +----------------------+
                                                                                         |
                                                                                         v
+------------------+     +--------------------+     +---------------------+     +----------------------+
| App redirects to |     | Server Components   |     | middleware.ts        |     | /auth/callback       |
| /projects or     |<----| query data via      |<----| supabase.auth.       |<----| exchanges token_hash |
| /onboarding      |     | createClient()      |     | getUser() checks     |     | for JWT session      |
+------------------+     +--------------------+     | session on protected +     +----------------------+
                                                    | routes               |
                                                    +---------------------+
```

**Design notes**:
- Magic link is the primary interactive auth flow. Password-based signin exists only for headless callers via `POST /api/v1/auth/signin`.
- The `/auth/callback` handler writes an audit row to `magic_link_tokens` + `magic_link_token_secrets` (service_role only) for replay detection.
- `middleware.ts` protects `/projects` and `/onboarding` — unauthenticated users are redirected to `/login?next=<path>`.
- The `bk_active_ws` cookie (90-day httpOnly) is an application-level cookie, not an auth cookie — it stores the user's last selected workspace for context switching.

---

## 3. Critical Business Journeys

### 3.1 Journey J1 — CLI/CI Agent Bootstraps Access (Headless Auth + PAT)

**Business purpose**: A CI pipeline or CLI tool goes from zero to fully authenticated in one API call, receiving both a Supabase session (for direct PostgREST access) and a scoped PAT (for calling the REST API).

```
Client                    POST /api/v1/auth/signin            Supabase Auth          Supabase DB
  |                               |                              |                      |
  |--- {email, password,         |                              |                      |
  |    pat_scopes?} ------------>|                              |                      |
  |                               |                              |                      |
  |                               |--- signInWithPassword() --->|                      |
  |                               |                              |                      |
  |                               |<--- session (JWT) ---------|                      |
  |                               |                              |                      |
  |                               |--- mint PAT via createAdminClient() ------------>|
  |                               |   (generates secret,                                |
  |                               |    SHA-256 -> access_token_secrets,                 |
  |                               |    prefix -> access_tokens)                         |
  |                               |                              |                      |
  |<--- { user, session,          |                              |                      |
  |      pat: { token, id,        |                              |                      |
  |      scopes, expires_at } } --|                              |                      |
  |                               |                              |                      |
  |--- uses pat.token as Bearer   |                              |                      |
  |    on all subsequent calls    |                              |                      |
```

1. CLI sends `POST /api/v1/auth/signin` with `{ email, password, pat_name?, pat_scopes? }`. No auth header is needed — this is a public bootstrap endpoint.
2. Server calls Supabase Auth `signInWithPassword`. On failure (401 from Supabase), maps to the canonical `unauthorized` error envelope.
3. On success, server uses the `service_role` admin client to mint a PAT: generates 32 random bytes, stores SHA-256 in `access_token_secrets`, token prefix in `access_tokens`.
4. Returns the Supabase session, user info, and the raw PAT (`bk_pat_<prefix>.<secret>`) in one response body. The `warning` field reminds the client to store the token — it is unrecoverable.
5. All subsequent API calls use `Authorization: Bearer bk_pat_<prefix>.<secret>`.

**Endpoints involved**: `POST /api/v1/auth/signin`
**Entities touched**: `auth.users` (read via Supabase Admin), `access_tokens`, `access_token_secrets`
**Feature IDs**: (business-feature-map.md missing — feature references will be added when available)

### 3.2 Journey J2 — Interactive User Onboarding (Magic Link → Workspace)

**Business purpose**: A first-time user discovers Bunkai, logs in, and creates their first workspace — all without typing a password.

```
User Browser             POST /magic-link        /auth/callback         POST /workspaces
  |                           |                      |                       |
  |--- enters email --------->|                      |                       |
  |                           |--- signInWithOtp() ->|                       |
  |                           |                      |--- (Supabase sends    |
  |                           |                      |    magic link email)  |
  |                           |                      |                       |
  |--- clicks email link -----|--------------------->|                       |
  |                           |                      |--- verifyOtp() ------>|
  |                           |                      |<-- session JWT -------|
  |                           |                      |                       |
  |<--- 302 /onboarding ------|                      |                       |
  |   (user has 0 workspaces) |                      |                       |
  |                           |                      |                       |
  |--- POST /api/v1/workspaces { name, slug } ------------------------------>|
  |                           |                      |                       |
  |                           |                      |    bunkai_bootstrap_  |
  |                           |                      |    workspace RPC:     |
  |                           |                      |    INSERT workspace + |
  |                           |                      |    INSERT member(owner)|
  |                           |                      |    (SECURITY DEFINER) |
  |                           |                      |                       |
  |<--- { workspace } --------|                      |                       |
  |     redirect /projects    |                      |                       |
```

1. User lands on `/login`, enters email. Client POSTs `POST /api/v1/auth/magic-link` with `{ email }`.
2. Server rate-limits by checking `magic_link_tokens` for recent issuances to the same email, then calls Supabase Auth `signInWithOtp`.
3. Supabase GoTrue generates an OTP and sends a magic link email (via Resend in production; Supabase's built-in template in MVP). A record is written to `magic_link_tokens` + `magic_link_token_secrets` for replay detection.
4. User clicks the link → `/auth/callback` exchanges the `token_hash` for a session JWT. The callback sets the Supabase session cookie.
5. `middleware.ts` checks: is the user a member of any workspace? If no workspaces → redirect to `/onboarding`.
6. User provides a slug and name on the onboarding page. Client POSTs `POST /api/v1/workspaces` with `{ name, slug }`.
7. Server calls the `bunkai_bootstrap_workspace` SECURITY DEFINER RPC, which atomically INSERTs into `workspaces` and `workspace_members` (role=owner) in one transaction. Returns the workspace.
8. User is redirected to `/(app)/projects`.

**Endpoints involved**: `POST /api/v1/auth/magic-link`, `POST /api/v1/workspaces`, `GET /api/v1/workspaces`
**Entities touched**: `auth.users`, `magic_link_tokens`, `magic_link_token_secrets`, `workspaces`, `workspace_members`
**Feature IDs**: (business-feature-map.md missing)

### 3.3 Journey J3 — PAT Lifecycle (Create, Use, Revoke)

**Business purpose**: A workspace admin issues a scoped PAT for the CI pipeline, the pipeline uses it for test runs, and the admin later revokes it — all without exposing credentials.

```
Admin (cookie)            POST /tokens              Bearer Verification           PATCH /tokens/[id]
  |                           |                           |                            |
  |--- { name, scopes,       |                           |                            |
  |     expires_in_days?,    |                           |                            |
  |     workspace_id? } ---->|                           |                            |
  |                           |--- mint PAT via          |                            |
  |                           |    createAdminClient()   |                            |
  |                           |    INSERT access_tokens  |                            |
  |                           |    + access_token_secrets|                            |
  |                           |                           |                            |
  |<--- { id, token, name,   |                           |                            |
  |      scopes, expires_at, |                           |                            |
  |      warning } ----------|                           |                            |
  |                           |                           |                            |
  |  [Admin shares token once with CI pipeline]          |                            |
  |                           |                           |                            |
  |                           |    CI uses `Authorization: Bearer bk_pat_*` --------->|
  |                           |                           |--- O(1) prefix lookup     |
  |                           |                           |--- SHA-256 compare        |
  |                           |                           |--- check revoked/expired  |
  |                           |                           |<-- BearerContext ---------|
  |                           |                           |                            |
  |--- PATCH /api/v1/tokens/  |                           |                            |
  |    [id] { revoked: true } |                           |                            |
  |                           |                           |                            |
  |<--- 204 (soft-deleted)    |                           |                            |
  |                           |                           |                            |
  |                           |    Subsequent CI calls with same token:               |
  |                           |    revoked_at != null → 401 "Invalid token"            |
```

1. Admin (cookie-authenticated) POSTs to `POST /api/v1/tokens` with `{ name, scopes, workspace_id?, expires_in_days? }`. RLS policy `access_tokens_insert_own` ensures the caller can only create tokens for themselves.
2. Server generates a random 32-byte secret, computes SHA-256, stores hash in `access_token_secrets` (service_role only), stores prefix + metadata in `access_tokens`.
3. Raw token `bk_pat_<prefix>.<secret>` is returned exactly once. The `warning` field reminds the caller to store it.
4. CI pipeline attaches `Authorization: Bearer bk_pat_<prefix>.<secret>` to every API call.
5. Bearer middleware: splits prefix + secret, looks up `access_tokens` by `token_prefix` (indexed, O(1)), fetches SHA-256 hashes from `access_token_secrets` for candidate rows, compares. Also checks `revoked_at IS NULL` and `expires_at > now()`.
6. Admin revokes the token via `PATCH /api/v1/tokens/[id]` with `{ revoked: true }`. Soft delete — the row stays for audit. No DELETE policy exists.
7. Subsequent use of the revoked token: `revoked_at IS NOT NULL` → uniform 401.

**Endpoints involved**: `POST /api/v1/tokens`, `GET /api/v1/tokens`, `PATCH /api/v1/tokens/[id]`
**Entities touched**: `access_tokens`, `access_token_secrets`
**Feature IDs**: (business-feature-map.md missing)

### 3.4 Journey J4 — Workspace Team Management (Invite → Accept)

**Business purpose**: A workspace admin brings a colleague into the team by issuing an invitation token. The colleague redeems the token and immediately gains the role assigned on the invite.

```
Admin (cookie)       POST /invites              Invitee                POST /invites/accept
  |                      |                        |                         |
  |--- { email, role } ->|                        |                         |
  |                      |--- generate token      |                         |
  |                      |--- SHA-256 → secrets   |                         |
  |                      |--- INSERT invite       |                         |
  |                      |    (7-day expiry)      |                         |
  |                      |                        |                         |
  |<--- { invite, token, |                        |                         |
  |      accept_url } ---|                        |                         |
  |                      |                        |                         |
  |  [Admin shares accept_url with invitee]       |                         |
  |                      |                        |                         |
  |                      |                        |--- POST /invites/accept |
  |                      |                        |    { token } ---------->|
  |                      |                        |                         |
  |                      |                        |    verify: exists?      |
  |                      |                        |    not expired?         |
  |                      |                        |    not revoked?         |
  |                      |                        |    not accepted?        |
  |                      |                        |    email matches caller?|
  |                      |                        |                         |
  |                      |                        |    INSERT workspace_    |
  |                      |                        |    members (role from   |
  |                      |                        |    invite, active)      |
  |                      |                        |    UPDATE invite.       |
  |                      |                        |    accepted_at          |
  |                      |                        |                         |
  |                      |                        |<--- { ok, workspace_id,  |
  |                      |                        |      role } ------------|
```

1. Admin or owner (cookie-authenticated) POSTs to `POST /api/v1/workspaces/[id]/invites` with `{ email, role }`. RLS policy restricts this to admins/owners.
2. Server generates a random token, computes SHA-256, stores hash in `workspace_invite_secrets` (service_role only), inserts invite row with 7-day expiry.
3. Raw token is returned once in the response along with `accept_url`. Admin shares the URL with the invitee.
4. Invitee (must be signed in) POSTs to `POST /api/v1/invites/accept` with `{ token }`.
5. Server hashes the token, looks up `workspace_invite_secrets`, validates: the invite exists, is not expired, not revoked, not already accepted, and the invite email matches the authenticated caller's email.
6. On success: INSERTs into `workspace_members` with the role from the invite and `status = 'active'`. Updates `workspace_invites.accepted_at`. The invite row stays for audit — no DELETE policy.
7. Invitee is now an active member and can see workspace data immediately.

**Endpoints involved**: `POST /api/v1/workspaces/[id]/invites`, `GET /api/v1/workspaces/[id]/invites`, `POST /api/v1/invites/accept`, `DELETE /api/v1/workspaces/[id]/invites/[inviteId]`
**Entities touched**: `workspace_invites`, `workspace_invite_secrets`, `workspace_members`
**Feature IDs**: (business-feature-map.md missing)

### 3.5 Journey J5 — User Identity Introspection (GET /me)

**Business purpose**: Every authenticated client starts by calling `/me` to answer "who am I, which workspaces can I access, and what is my active context?" This is the first call after auth bootstrap and it sets the scope for everything that follows.

```
Client                    GET /api/v1/me                Supabase DB
  |                            |                            |
  |--- (auth: cookie or PAT) ->|                            |
  |                            |--- resolve auth:           |
  |                            |    1. Bearer? -> userId     |
  |                            |    2. Cookie? -> userId    |
  |                            |    3. Neither -> 401       |
  |                            |                            |
  |                            |--- SELECT auth.users       |
  |                            |    WHERE id = userId ----->|
  |                            |                            |
  |                            |--- SELECT ws JOIN members  |
  |                            |    WHERE user_id = userId  |
  |                            |    (RLS: self+admin)------>|
  |                            |                            |
  |                            |--- Read bk_active_ws       |
  |                            |    cookie (if session)     |
  |                            |    OR PAT workspace_id     |
  |                            |    (if Bearer)             |
  |                            |                            |
  |<--- { user, workspaces[], |                            |
  |      active_workspace_id, |                            |
  |      auth: { source,      |                            |
  |      scopes } } ----------|                            |
```

1. Client sends `GET /api/v1/me`. Auth is resolved by the dual-mode handler in `lib/api/auth.ts` — Bearer checked first, then cookie session.
2. Server queries `auth.users` for the resolved `userId` to get email and metadata.
3. Server queries `workspace_members` JOIN `workspaces` for all workspaces the user belongs to (with roles and status). RLS filters this to workspaces where the user is an active member.
4. Server determines the active workspace: if session-based, reads the `bk_active_ws` cookie; if PAT-based with a `workspace_id` on the token, uses that; otherwise `null`.
5. Response returns the full identity snapshot: user info, workspace list, active workspace, and `auth.source` (`cookie` or `bearer`) with granted scopes. Clients branch on `auth.source` to know whether they can refresh or not (PATs cannot refresh; cookie sessions auto-refresh via Supabase SSR).

**Endpoints involved**: `GET /api/v1/me`, `POST /api/v1/me/active-workspace`
**Entities touched**: `auth.users`, `workspaces`, `workspace_members`
**Feature IDs**: (business-feature-map.md missing)

### 3.6 Journey J6 — POST Idempotency Protection

**Business purpose**: Every POST endpoint is protected against accidental double-submission. A CI pipeline that retries on a network timeout does not create duplicate workspaces, duplicate tokens, or duplicate invites — the idempotency layer replays the stored response instead of re-executing the handler.

```
Client                    POST /api/v1/*                Idempotency Layer          Idempotency DB
  |                            |                            |                           |
  |--- Idempotency-Key:       |                            |                           |
  |    "ci-run-8472-token" -->|                            |                           |
  |                            |--- extract key from header |                           |
  |                            |                            |                           |
  |                            |--- SHA-256(request body)   |                           |
  |                            |                            |                           |
  |                            |--- SELECT idempotency_keys |                           |
  |                            |    WHERE (user, endpoint,  |                           |
  |                            |    key) -------------------------->>------------------->|
  |                            |                            |                           |
  |                            |    [CASE: row exists]      |                           |
  |                            |                            |                           |
  |                            |    status = 'succeeded' +  |                           |
  |                            |    same request_hash       |                           |
  |                            |    → return stored         |                           |
  |                            |    response_snapshot       |                           |
  |                            |    (no re-execution)       |                           |
  |                            |                            |                           |
  |                            |    status = 'succeeded' +  |                           |
  |                            |    different request_hash  |                           |
  |                            |    → 409 Conflict          |                           |
  |                            |    (replay with diff body) |                           |
  |                            |                            |                           |
  |                            |    status = 'failed'       |                           |
  |                            |    → allow retry           |                           |
  |                            |    (key reusable)          |                           |
  |                            |                            |                           |
  |                            |    [CASE: no row exists]   |                           |
  |                            |    INSERT status='pending' |                           |
  |                            |    → execute handler       |                           |
  |                            |    → on success: UPDATE    |                           |
  |                            |      status='succeeded',   |                           |
  |                            |      response_snapshot     |                           |
  |                            |    → on error: UPDATE      |                           |
  |                            |      status='failed'       |                           |
  |                            |    (key reusable)          |                           |
```

1. Client includes `Idempotency-Key: <8-128 chars, [a-zA-Z0-9_-]>` on every POST request. The key should be unique per operation intent.
2. The `withApiHandler()` wrapper extracts the key, computes SHA-256 of the request body, and queries `idempotency_keys` for `(user_id, endpoint, key)`.
3. If a row exists with `status = 'succeeded'` and the same `request_hash` → the stored `response_snapshot` (JSONB) is returned verbatim. The handler never executes.
4. If a row exists with `status = 'succeeded'` but a different `request_hash` → 409 Conflict. The same idempotency key was used with different data — likely a bug in the client's key generation.
5. If a row exists with `status = 'failed'` → the key is reusable. The handler executes normally.
6. If no row exists → INSERT `status = 'pending'`, execute the handler. On success, UPDATE to `succeeded` with the response snapshot. On error, UPDATE to `failed` so the key can be retried.
7. Keys expire after 24 hours (`expires_at` column). No cleanup cron exists yet — rows accumulate (discovery gap).

**Endpoints involved**: All POST endpoints — `POST /api/v1/auth/magic-link`, `POST /api/v1/auth/signin`, `POST /api/v1/auth/signup`, `POST /api/v1/workspaces`, `POST /api/v1/tokens`, `POST /api/v1/workspaces/[id]/invites`, `POST /api/v1/workspaces/[id]/invites/[inviteId]`, `POST /api/v1/invites/accept`, `POST /api/v1/me/active-workspace`
**Entities touched**: `idempotency_keys`
**Feature IDs**: (business-feature-map.md missing)

---

## 4. Architecture Behind the API

### 4.1 Layered Diagram

```
+------------------------------------------------------------------------------------------+
|                                                                                          |
|                          CLIENT                                                           |
|              (Browser, CLI, CI pipeline, AI agent)                                        |
|                                                                                          |
+---------------------------------------+--------------------------------------------------+
                                        |
                                        v
+------------------------------------------------------------------------------------------+
|                                VERCEL EDGE                                                |
|                    Next.js middleware.ts — session check, cookie refresh                   |
+---------------------------------------+--------------------------------------------------+
                                        |
                                        v
+------------------------------------------------------------------------------------------+
|                            NEXT.JS 15 APP ROUTER                                          |
|                                                                                          |
|   +--------------------+  +--------------------+  +--------------------+                  |
|   |  Route Handlers    |  |  API Wrapper       |  |  Auth Layer        |                  |
|   |  app/api/v1/*      |  |  withApiHandler()  |  |  requireAuth()     |                  |
|   |                    |  |                    |  |                    |                  |
|   |  - Zod validation  |  |  - x-request-id    |  |  - Bearer PAT      |                  |
|   |  - Business logic  |  |  - JSON access log |  |  - Cookie session  |                  |
|   |  - Error handling  |  |  - Error mapping   |  |  - Scope gating    |                  |
|   +--------------------+  +--------------------+  +--------------------+                  |
|                                                                                          |
|   +---------------------------------------------------------------------+                |
|   |                    Idempotency Layer                                 |                |
|   |  Idempotency-Key header → SHA-256(request body) → replay / execute  |                |
|   +---------------------------------------------------------------------+                |
|                                                                                          |
+---------------------------------------+--------------------------------------------------+
                                        |
                                        v
+------------------------------------------------------------------------------------------+
|                              SUPABASE CLOUD                                               |
|                                                                                          |
|   +--------------------+  +--------------------+  +--------------------+                  |
|   |  PostgREST         |  |  Supabase Auth (GoTrue)                 |                   |
|   |                    |  |                                        |                   |
|   |  - Server client   |  |  - signInWithOtp (magic link)          |                   |
|   |    (user JWT, RLS) |  |  - signInWithPassword (headless)       |                   |
|   |  - Admin client    |  |  - getUser (session validation)        |                   |
|   |    (service_role,  |  |  - verifyOtp (callback exchange)       |                   |
|   |     bypasses RLS)  |  |  - signUp (headless signup)            |                   |
|   +--------------------+  +--------------------+--------------------+                  |
|                                                                                          |
|   +--------------------+                                                               |
|   |  PostgreSQL 15     |                                                               |
|   |                    |                                                               |
|   |  - 20 tables (public schema)                                                        |
|   |  - RLS on every table                                                              |
|   |  - 6 RPC functions                                                                 |
|   |  - 4 SECURITY DEFINER helpers                                                      |
|   |  - 2 triggers (updated_at, full-text search)                                       |
|   |  - 3 secret sibling tables (*_secrets)                                             |
|   +--------------------+                                                               |
|                                                                                          |
+---------------------------------------+--------------------------------------------------+
                                        |
                                        v
+------------------------------------------------------------------------------------------+
|                              EXTERNAL SERVICES                                            |
|                                                                                          |
|   +--------------------+  +--------------------+                                          |
|   |  Resend            |  |  Jira Cloud         |                                          |
|   |  (configured,      |  |  (passive link via  |                                          |
|   |   not sending MVP) |  |   external_id/url)  |                                          |
|   +--------------------+  +--------------------+                                          |
|                                                                                          |
+------------------------------------------------------------------------------------------+
```

### 4.2 Component Table

| Component | Role | Persistence/Integrations touched | Why it matters for QA |
|---|---|---|---|
| **Route Handlers** (`app/api/v1/*`) | Business logic: validate input, call services, return responses | Supabase DB (via server/admin client), Supabase Auth | Every endpoint is a test surface. Dual-mode auth means each test needs both a cookie and a Bearer variant where applicable. |
| **API Wrapper** (`withApiHandler()`) | Cross-cutting: request-id, JSON logging, Zod→ApiError mapping, idempotency | stdout (Vercel logs), `idempotency_keys` table | Error envelope contract is the primary assertion target. Branch on `error.code`, not `error.message`. `x-request-id` enables log correlation. |
| **Auth Layer** (`requireAuth()`, `requireScopeOrCookie()`) | Dual-mode authentication: Bearer PAT → cookie fallback | `access_tokens`, `access_token_secrets`, Supabase Auth session | Bearer-first priority means a stale cookie never shadows an explicit PAT. Cookie sessions are unscoped — scope-only gating uses `requireScopeOrCookie()`. |
| **Bearer Middleware** (`requireBearerToken()`) | PAT parsing, prefix lookup, constant-time hash compare, revocation check | `access_tokens` (prefix index), `access_token_secrets` (service_role) | Uniform 401 on all failure paths — never test for different error messages per failure mode. `last_used_at` is fire-and-forget. |
| **Idempotency Layer** | POST replay protection: store response snapshot, detect duplicate payloads | `idempotency_keys` (24h TTL, owner-only RLS) | Tests for POST endpoints MUST include a unique `Idempotency-Key` per operation intent. Retry-with-same-payload must return the stored response, not re-execute. |
| **Supabase Server Client** (`createClient()`) | Cookie-based PostgREST with user JWT; RLS evaluated as calling user | Supabase Auth session cookie | Test workspace data isolation: a viewer's client cannot SELECT rows they shouldn't see. RLS is the ultimate gate — not the API handler. |
| **Supabase Admin Client** (`createAdminClient()`) | service_role — bypasses RLS. Used for PAT verification, PAT minting, invite acceptance, idempotency, workspace bootstrap | All tables including `*_secrets` | Must never leak to the browser bundle. Used in test fixtures for DB seeding and cleanup. |
| **RPC Functions** (Postgres) | `bunkai_bootstrap_workspace`, `bunkai_save_atc`, 4 RLS helpers | Direct DB calls (PostgREST `/rpc` endpoint) | SECURITY DEFINER functions bypass RLS internally. Test that these cannot be called by unauthorized roles (EXECUTE revoked from `anon` and `public`). |

---

## 5. External Integrations

| Service | Trigger | Direction | Failure mode (user-visible) | Journeys affected |
|---|---|---|---|---|
| **Supabase Auth (GoTrue)** | `POST /api/v1/auth/magic-link` (magic link), `POST /api/v1/auth/signin` (password), `POST /api/v1/auth/signup` (user creation) | Outbound sync | Upstream error → `ApiError('upstream_error')` with HTTP 502. Magic-link rate-limit (4/hour/email on free tier) → 429. Invalid credentials → 401 with "Invalid login credentials." from Supabase. | J1 (Headless Auth), J2 (Onboarding) |
| **Supabase PostgREST** | Every data access: `createClient()` (user JWT) and `createAdminClient()` (service_role) | Outbound sync | PostgREST unreachable → 502 `upstream_error`. RLS violation → PostgREST returns 0 rows (silent — indistinguishable from "no matching rows"). Constraint violations (unique slug, FK) → `ApiError('conflict')` with HTTP 409. | All journeys |
| **Resend** | `POST /api/v1/auth/magic-link` (via Supabase Auth → Resend) | Outbound async | **MVP: not sending.** Email delivery is gated. Magic links rely on Supabase's built-in email template. Invite emails (future `POST /workspaces/[id]/invites`) will also gate on Resend availability. | J2 (Onboarding), J4 (Invitation) |
| **Jira Cloud** | None — passive link only. `user_stories.external_id` / `external_url` carry Jira issue references but no API calls are made. | None (planned) | N/A — no runtime dependency. If Jira is unreachable, Bunkai still works; story→ATC links use `external_id` as a plain text reference. | N/A (future) |

---

## 6. Cross-References

### 6.1 Data-Map Entities Exposed via API

| Entity | API endpoint(s) that expose it | Data-map anchor |
|---|---|---|
| Workspace | `GET /api/v1/workspaces`, `POST /api/v1/workspaces`, `GET/PATCH /api/v1/workspaces/[id]` | `business-data-map.md` §2.2 — Workspace |
| Workspace Member | `GET /api/v1/me` (workspaces list with roles), implicitly via invite accept | `business-data-map.md` §2.2 — Workspace Member |
| Access Token (PAT) | `POST /GET /api/v1/tokens`, `PATCH /api/v1/tokens/[id]` (revoke) | `business-data-map.md` §2.2 — Access Token · §3.4 Flow B4 |
| Workspace Invite | `POST /GET /api/v1/workspaces/[id]/invites`, `POST /api/v1/invites/accept`, `POST/DELETE /api/v1/workspaces/[id]/invites/[inviteId]` | `business-data-map.md` §2.2 — Workspace Invite · §3.2 Flow B2 |
| Magic Link Token | `POST /api/v1/auth/magic-link` (implicit — audit trail written) | `business-data-map.md` §2.2 — Magic Link Token · §3.1 Flow B1 |
| Idempotency Key | All POST endpoints (via `Idempotency-Key` header) | `business-data-map.md` §2.2 — Idempotency Key |
| ATC (indirect) | `bunkai_save_atc` RPC (called from the web app, not yet exposed as a dedicated REST endpoint) | `business-data-map.md` §2.2 — ATC · §3.3 Flow B3 |

### 6.2 Feature-Map Features

`business-feature-map.md` does not exist. Once generated via the `/business-feature-map` command, feature IDs (FEAT-NNN) will be added here to link each API journey to its feature owner.

### 6.3 OpenAPI Spec & TypeScript Types

| Artifact | Location | Purpose |
|---|---|---|
| OpenAPI 3.1 spec | `public/openapi.json` in `upex-bunkai-tms` (also served at `/api/openapi` and browsable via Scalar UI at `/api/docs`) | Machine-readable endpoint catalog: request/response shapes, security schemes, error codes |
| TypeScript types | `api/schemas/` in this QA repo (generated by `bun run api:sync`) | Type-safe API client code, test data factories with Zod validation |
| Generated Supabase DB types | `lib/types/supabase.ts` in `upex-bunkai-tms` (generated by `bun run types:gen`) | Entity-level type definitions for test fixtures and DB seeding |

### 6.4 Endpoint Inventory

For the full endpoint catalog with request/response schemas, see:
- **Interactive**: Scalar UI at `https://upexbunkai.vercel.app/api/docs` (or local `http://localhost:3000/api/docs`)
- **Machine-readable**: `public/openapi.json` → `GET /api/openapi`
- **Type-safe**: `api/schemas/` → `bun run api:sync`

The 15 OpenAPI-documented endpoints at `/api/v1` are:
`GET /api/v1` (version discovery), `GET /api/v1/health`, `POST /api/v1/auth/magic-link`, `POST /api/v1/auth/signin`, `POST /api/v1/auth/signup`, `POST /GET /api/v1/tokens`, `PATCH /api/v1/tokens/[id]`, `GET /api/v1/me`, `POST /api/v1/me/active-workspace`, `POST /GET /api/v1/workspaces`, `GET/PATCH /api/v1/workspaces/[id]`, `POST /GET /api/v1/workspaces/[id]/invites`, `POST/DELETE /api/v1/workspaces/[id]/invites/[inviteId]`, `POST /api/v1/invites/accept`.

---

## 7. Discovery Gaps

| # | Gap | Severity | Notes |
|---|---|---|---|
| G1 | **No ATC CRUD REST endpoints** | HIGH | The `bunkai_save_atc` RPC handles ATC writes from the web app, but there is no dedicated `POST /GET /PATCH /DELETE /api/v1/atcs` or `/api/v1/projects` route. ATC authoring is a core business flow but is not directly accessible via the REST API surface — it relies on the browser calling PostgREST directly or the RPC. The OpenAPI spec covers only auth, tokens, workspaces, and invites — not projects, modules, stories, or ATCs. |
| G2 | **`business-feature-map.md` is missing** | MEDIUM | The `/business-feature-map` command has not been run. Feature IDs (FEAT-NNN) referenced in journey sections cannot be resolved. Once generated, this document's §3 journeys should be cross-linked to feature IDs and the feature-map should be enriched with API endpoint mappings from this document. |
| G3 | **Resend email not active in MVP** | MEDIUM | Magic-link and invite email delivery uses Supabase's built-in email template. The production flow (Resend for custom branded emails) is gated. Journeys J2 (Onboarding) and J4 (Invitation) will change behavior when Resend is activated — test plan should cover both "Supabase default email" and "Resend custom email" paths. |
| G4 | **No idempotency key cleanup** | LOW | `idempotency_keys` has a 24h TTL on `expires_at` but no cron job or manual cleanup exists. Rows accumulate indefinitely. A future cleanup mechanism (PgBouncer-aware `pg_cron` job or Vercel Cron) should be verified. |
| G5 | **No API rate limiting at the infrastructure level** | MEDIUM | The only rate-limiting is Supabase's built-in OTP throttle (4/hour/email on free tier). PATs with `run:execute` scope could hammer any endpoint without throttling. No WAF rules, `@upstash/ratelimit`, or token-level quota system exists. |
| G6 | **Webhook surface is empty** | LOW | The OpenAPI spec declares `"webhooks": {}`. No inbound or outbound webhook infrastructure exists. Jira integration is a passive `external_id` link; CI/CD test results cannot be pushed back to Bunkai; there is no event bus for "ATC created", "PAT revoked", or "member invited". Event-driven integrations will require this infrastructure. |
| G7 | **API versioning is single-track** | LOW | Only `/api/v1` exists with no deprecation strategy for breaking changes. A `/api/v2` migration path with sunset headers would be needed before any backward-incompatible schema change. |
| G8 | **No `PATCH /api/v1/tokens/[id]` documented for non-revoke updates** | LOW | The OpenAPI spec documents `DELETE /tokens/[id]` for revocation (soft-delete via `PATCH revoked_at`). Token name updates or scope changes are not exposed. |
| G9 | **Jira sync is entirely unimplemented** | MEDIUM | `user_stories.external_id` and `external_url` carry Jira references but no import/sync/status-push code exists. The `/api/v1` does not expose a `/projects` or `/stories` endpoint for external systems to push data in. Future Jira integration will need new REST endpoints or webhooks, not just passive link columns. |

---

*End of Business API Map. Cross-reference with `business-data-map.md` (data-centric view), OpenAPI spec at `public/openapi.json` (endpoint catalog), and `bun run api:sync` output at `api/schemas/` (TypeScript types).*
