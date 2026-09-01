# Master Test Plan — Bunkai TMS

```
+==========================================================================================+
|                                                                                         |
|   MASTER TEST PLAN                                                                      |
|                                                                                         |
|   Bunkai TMS — What to test in this system, and why it matters.                         |
|   Multi-tenant test management. 20 tables. 15 API endpoints. 4 RBAC roles.              |
|   Zero tests today. Starting from scratch.                                               |
|                                                                                         |
|   Generated: 2026-07-16                                                                 |
|   Sources: business-data-map.md, domain-glossary.md, SRS/, infrastructure.md,           |
|            risk-assessment.md                                                           |
|                                                                                         |
+==========================================================================================+
```

---

## 1. Executive Risk Map

Bunkai's fragility clusters around four areas: the front door (auth is dual-mode — break one path and half your users are locked out), the core work product (ATC saves are atomic RPC transactions with child-row replacement — a single constraint violation rolls back everything silently), the multi-tenancy boundary (RLS on every table — one misconfigured policy and data leaks across workspaces with no visible symptom), and the secrets layer (PAT hashes and invite tokens live in separate tables with `service_role`-only access — if a QA role accidentally gets SELECT on those tables, every automation token in the system is exposed).

Below, every flow with a HIGH or CRITICAL risk rating. Rankings use a product of business impact, breakage likelihood, and blast radius. Evidence for each is grounded in the business data map and SRS.

| Priority  | Flow                                      | Why it matters                                                    | Depends on / Affects                     |
|-----------|-------------------------------------------|-------------------------------------------------------------------|------------------------------------------|
| CRITICAL  | Auth — Magic-Link Login + Session         | Front door. Broken = nobody gets in. Dual-mode complexity.        | Every flow gated by authentication       |
| CRITICAL  | ATC Authoring & Atomic Save               | The product. Broken = core value prop destroyed.                  | Module tree, AC anchoring, search, PAT   |
| CRITICAL  | Multi-Tenancy Isolation (RLS)             | Cross-tenant data leak = existential risk. Silent failure mode.   | Every table. Every query. Every policy.  |
| CRITICAL  | Secret Isolation (PAT + Invite hashes)     | Exposed secrets = all automation tokens + invites compromised.    | B4 (PAT), B5 (Headless Auth), B2 (Invite) |
| HIGH      | Headless Auth — Signin / Signup + PAT Mint| CI/CD entry point. Broken = automation pipelines dead.            | B4 (PAT), B6 (Introspection)             |
| HIGH      | Workspace Bootstrap (RPC)                 | First-run experience. Broken = nobody can start using the product.| B1 (Onboarding), B7 (Workspace Switch)   |
| HIGH      | Team Invitation                           | Team growth blocked. Token expiry, revocation, rotation edge cases.| B1 (existing users unaffected)           |
| HIGH      | Data Integrity — Atomic Child-Row Replace  | Corrupted ATC saves = silent data loss. RPC is the only writer.   | B3 (ATC Authoring)                       |

Flows not listed here (User Introspection, Active Workspace Switching) fall below the HIGH threshold and are handled in the pre-release checklist.

---

## 2. What to Test First — and Why

### 2.1 Auth — Magic-Link Login + Session (CRITICAL)

**Why it matters**

This is the only path a browser user takes to enter the system. If magic-link issuance fails, the login page is a dead end. If the callback route fails to exchange the OTP for a session, the user clicks the email link and gets... nothing. If session refresh silently fails, the user is kicked out mid-ATC-edit with unsaved work. There is no fallback auth path for browser users — password auth exists only for headless flows.

**What commonly breaks**

- **GoTrue rate-limiting returns 429** — the endpoint maps it to `rate_limited`, but the client may not handle it gracefully. Users see a spinner forever.
- **`next` redirect open-redirect bypass** — the endpoint validates basic shape (`starts with /`, `not //`), but the real guard is at `/auth/callback`. If both validators disagree on edge cases, an attacker gets a redirect primitive.
- **Audit row failure (`recordIssuance`)** is fire-and-forget. If it throws, the user gets `{ ok: true }` but the audit log is incomplete. You won't know until you query `magic_link_tokens` and find gaps.
- **Session cookie not set on callback response** — Supabase SSR client must write the cookie. If `@supabase/ssr` misbehaves or the response headers get stripped by middleware, the user is authenticated for one request and anonymous on the next.
- **Resend is not sending in MVP** — magic links are returned in API responses or logged to stdout. In production, this becomes a full email delivery dependency. Test it now with Supabase's `admin.generateLink()` before Resend goes live.

**Dependencies**

- Supabase GoTrue (external — magic-link issuance, OTP verification, JWT session minting)
- Resend (external — email delivery, not active in MVP)
- Supabase PostgreSQL (`magic_link_tokens` + `magic_link_token_secrets` for audit)
- `/auth/callback` route (OTP exchange → session cookie)
- `middleware.ts` (session check on protected routes)

**What an experienced QA would check**

- Magic-link issuance returns `{ ok: true }` for both existing and non-existing emails — uniform response, no user enumeration vector.
- The `next` parameter is validated at both layers (endpoint AND callback) and cannot produce an open redirect to an external domain.
- Session cookie is set and readable by middleware on the immediate next request — no one-request-auth-then-anonymous bug.
- Rate-limiting (GoTrue 429) produces a client-visible error, not a silent hang.
- Audit rows in `magic_link_tokens` are created even when GoTrue fails — verify by querying the table after a failed issuance.
- A session that expires mid-use is refreshed transparently by `@supabase/ssr`, not dropped.

---

### 2.2 ATC Authoring & Atomic Save (CRITICAL)

**Why it matters**

The ATC is Bunkai's core work product — the reason anyone pays for a test management system. ATC authoring touches 5 tables in a single atomic transaction (`atcs`, `atc_steps`, `atc_assertions`, `atc_acceptance_criteria`, plus the `tsv` trigger). The save RPC (`bunkai_save_atc`) does a DELETE-all-children-then-INSERT replacement strategy. If any child row violates a constraint (position uniqueness, FK integrity, CHECK on `layer`), the ENTIRE transaction rolls back — and the user sees a generic error with no indication of which field caused it.

**What commonly breaks**

- **Child-row replace race condition** — two saves on the same ATC in quick succession. Last write wins. No optimistic locking. Version bumps but doesn't prevent the overwrite.
- **Steps/assertions reordering** — the RPC deletes all children and re-inserts by position. If the client sends duplicate positions or gaps, the database constraint catches it (rollback), but the user has no way to know _which_ step is the problem.
- **AC anchoring edge cases** — the application-layer check requires at least one AC. If the client bypasses it (direct API call), the database currently allows an ATC with zero AC links (the anchoring moat is not structural yet — discovery gap G4).
- **`user_story_id` FK with ON DELETE RESTRICT** — if someone deletes a user story that has ATCs linked, the DB rejects the deletion. But the error message is a raw FK violation, not a helpful "this story has N ATCs attached."
- **Slug collision on save** — the RPC handles slug uniqueness. If the generated slug collides with an existing ATC in the same project, the RPC must either retry with a suffix or fail. The current behavior is not documented in application code.
- **`tsv` trigger silently failing** — the GIN-indexed full-text search vector is rebuilt by a BEFORE INSERT/UPDATE trigger. If the trigger function has a bug (e.g., `search_path` issue, NULL handling in `array_to_string`), the `tsv` column is stale and search returns wrong results — with NO error visible to the user or the API.

**Dependencies**

- `bunkai_save_atc` RPC (SECURITY INVOKER — RLS evaluated as caller)
- `atcs_refresh_tsv` trigger (full-text search index maintenance)
- `atcs_set_updated_at` trigger (timestamp maintenance)
- Module tree (`modules` table — ATCs are scoped to modules)
- `user_stories` table (FK constraint with RESTRICT delete)
- `acceptance_criteria` table (M:N anchoring via `atc_acceptance_criteria`)

**What an experienced QA would check**

- Save an ATC with steps, assertions, and AC anchors. Verify all 5 tables reflect the correct state. Then re-save with modified steps — verify old children were deleted, not orphaned.
- Concurrent saves from two clients on the same ATC. Does the second save silently overwrite the first? Is any data lost?
- Save with duplicate step positions, missing positions, or position gaps. Verify the constraint rejects the save and the error is surfaced to the client.
- Delete a user story that has ATCs attached. Verify the RESTRICT constraint fires and the client receives a meaningful error (not a raw Postgres code).
- Create an ATC, then search for it by title and by tag. Verify the `tsv` trigger populated the search vector correctly. Then update the title — search again to confirm the trigger fired on UPDATE.
- Save with zero AC anchors (bypass the client-side check). Verify whether the database allows it. If it does, flag G4 as a priority fix.

---

### 2.3 Multi-Tenancy Isolation — RLS (CRITICAL)

**Why it matters**

Every table in the `public` schema has Row-Level Security enabled. A single misconfigured policy — a missing `USING` clause, a helper function that returns true when it shouldn't, a new table added without RLS — and one workspace can see another workspace's ATCs, stories, and member lists. The failure mode is SILENT. There is no "data leak detected" alert. A user in Workspace A simply sees rows from Workspace B in their project tree, and you find out when they email support — or when a competitor screenshots your customer's test cases.

**What commonly breaks**

- **New table added without RLS** — the default in Postgres is no RLS. Every migration that adds a table MUST include `ALTER TABLE ... ENABLE ROW LEVEL SECURITY` plus policies. If a developer forgets, the table is world-readable.
- **SECURITY DEFINER helper misconfiguration** — the four helper functions (`bunkai_is_workspace_member`, `bunkai_can_write_workspace`, etc.) have `search_path = ''` and are `STABLE`. If a migration changes their logic or a new helper is introduced without these guards, RLS evaluation can behave unexpectedly.
- **`service_role` client used in the wrong place** — the admin client bypasses RLS entirely. If a developer accidentally uses `createAdminClient()` instead of `createClient()` in a user-facing query, RLS is gone for that endpoint.
- **RLS recursion (42P17)** — this already happened once (Migration 0005 fixed it). Inline EXISTS subqueries in RLS policies recurse infinitely because the policy on `workspace_members` tries to check itself. The fix was SECURITY DEFINER helpers. If a new policy re-introduces inline subqueries, 42P17 returns.
- **QA roles (`qa_inspector_ro`, `qa_inspector_rw`) misconfigured** — these roles exist specifically to allow DB inspection without seeing secret tables. If the Supabase dashboard grants them SELECT on `access_token_secrets`, the secret isolation is broken.

**Dependencies**

- All 20 tables' RLS policies
- 4 SECURITY DEFINER helper functions
- `supabase/migrations/` — every migration that touches schema
- Supabase dashboard (QA role grants are managed there, not in migrations)

**What an experienced QA would check**

- Create two workspaces (A and B). As a member of A only, attempt to SELECT from `workspaces`, `projects`, `modules`, `user_stories`, `atcs`, `access_tokens` for workspace B. Every query must return zero rows.
- As a `viewer` in workspace A, attempt INSERT/UPDATE/DELETE on any table. Every mutation must fail.
- Query the `access_token_secrets`, `magic_link_token_secrets`, and `workspace_invite_secrets` tables as `qa_inspector_ro` and `qa_inspector_rw`. Every query must return zero rows (or a permission denied error).
- Add a new table via migration, intentionally omit RLS. Verify that a test catches it — this should be a CI gate.
- Verify that `service_role` client usage is confined to documented paths: PAT verification, invite acceptance, activity log writes, idempotency key management. Grep the codebase for `createAdminClient` and audit every call site.

---

### 2.4 Secret Isolation — PAT + Invite Token Hashes (CRITICAL)

**Why it matters**

Migration 0011 moved token hashes out of the main tables into sibling `*_secrets` tables and revoked all access from `anon`, `authenticated`, `qa_inspector_ro`, and `qa_inspector_rw`. Only `service_role` can read hashes. This is the single most important security property in the system: if a QA role accidentally gets SELECT on `access_token_secrets`, every PAT ever issued — including those with `workspace:admin` scope — is exposed as a SHA-256 hash. While SHA-256 is preimage-resistant, the 256-bit random secret space combined with the 12-char prefix leak means an attacker with the hash table and the prefix can attempt offline cracking. This is not theoretical — PATs are bearer tokens. Anyone with the raw secret can impersonate the user.

**What commonly breaks**

- **New secret table added without revoking QA roles** — the pattern of "create sibling table, REVOKE ALL from non-service_role" must be followed for every new secret type. If a developer adds `webhook_secrets` without the revoke step, it's exposed.
- **Legacy hash columns not dropped** — Migration 0012 dropped `hash` columns from the main tables AFTER verification that Migration 0011 was correctly applied. If a rollback or partial migration leaves a `hash` column in `access_tokens` with data still in it, QA roles can read it.
- **Bearer middleware token comparison timing** — the middleware does SHA-256(provided_secret) and compares against the stored hash. If the comparison is not constant-time, an attacker can measure response latency to brute-force the secret byte-by-byte.
- **Token prefix (12 chars) reduces entropy** — the `bk_pat_<12-char-prefix>.<rest>` format means the first 12 chars of the base64url secret are stored in plaintext in `access_tokens.token_prefix`. An attacker who gets both the prefix and the hash has a significantly reduced search space.

**Dependencies**

- `access_token_secrets` table (schema + grants)
- `magic_link_token_secrets` table (schema + grants)
- `workspace_invite_secrets` table (schema + grants)
- Bearer middleware (`lib/api/middleware/bearer.ts` — hash comparison)
- PAT minting (`lib/api/pat.ts` — SHA-256 hashing)

**What an experienced QA would check**

- Direct DB query as `qa_inspector_ro`: `SELECT * FROM access_token_secrets` — must return permission denied or zero rows.
- Direct DB query as `qa_inspector_rw`: same assertion.
- Verify that `access_tokens.hash` is NULL for all rows (Migration 0012 completed).
- Mint a PAT, capture the raw token. Verify the stored hash matches SHA-256 of the secret portion. Verify the `token_prefix` is exactly the first 12 chars of the base64url-encoded secret.
- Attempt bearer auth with a PAT that has a wrong secret but correct prefix. Verify rejection is uniform (no timing leak).
- Revoke a PAT, verify the bearer middleware rejects it even with the correct secret. Then verify the raw secret cannot be recovered (no API returns it).

---

### 2.5 Headless Auth — Signin / Signup + PAT Mint (HIGH)

**Why it matters**

This is the CI/CD entry point. Every automated test runner, every CLI tool, every AI agent uses `POST /api/v1/auth/signin` or `/signup` to get a PAT. If signup creates the user but sign-in fails (BR-009), the account is orphaned — it exists but no one can use it. If PAT mint fails after successful auth, the caller gets a 500 with no token. If the response `warning` field is ignored and the PAT is not stored, the caller has no way to recover it — they must revoke and re-mint.

**What commonly breaks**

- **Orphaned account on signup** — `admin.auth.admin.createUser` succeeds, `signInWithPassword` fails. The user exists but has no session and no PAT. The only recovery path is the magic-link flow (B1), which defeats the purpose of headless signup.
- **Duplicate email on signup** — the code checks for `'already'` in the error message string. If Supabase changes the error wording, a duplicate email becomes a 500 instead of a 409.
- **PAT scopes not validated against workspace membership** — a PAT with `workspace:admin` scope should only work within workspaces the user belongs to. If the bearer middleware doesn't cross-check workspace membership, a global PAT gives admin access to workspaces the user left.
- **`pat_expires_in_days` boundary** — max 365. A PAT that expires in exactly 365 days (leap year edge case) or a PAT with `expires_at` set to the exact current timestamp should be tested.

**Dependencies**

- Supabase Auth (GoTrue — password verification, user creation)
- `lib/api/pat.ts` (PAT minting + SHA-256 hashing)
- `lib/api/middleware/bearer.ts` (bearer token verification)
- `access_tokens` + `access_token_secrets` tables

**What an experienced QA would check**

- Signup with a new email → 201, session cookies set, PAT returned in body, PAT works for subsequent API calls.
- Signup with an existing email → 409 conflict, clear message.
- Signin with correct credentials → 200, session cookies set, PAT returned, PAT works.
- Signin with wrong password → 401, uniform message (no "wrong password" vs "user not found" leak).
- Signup with minimal fields (only email + password) → verify defaults: `pat_name = 'cli-signup'`, all 4 scopes, no expiry.
- PAT returned in signup/signin response cannot be retrieved again via any endpoint.
- PAT with expiry: authenticate before and after `expires_at`. The bearer middleware must reject expired tokens.

---

### 2.6 Workspace Bootstrap — `bunkai_bootstrap_workspace` RPC (HIGH)

**Why it matters**

This is the ONLY path to create a user's first workspace. The RPC is SECURITY DEFINER — it bypasses RLS to solve the chicken-and-egg problem (you can't INSERT into `workspace_members` before the workspace exists, and you can't create a workspace without being a member). If this RPC fails, new users are stuck on the onboarding page forever. If it succeeds but the workspace row and member row are out of sync (partial commit), the user sees an empty workspace or a workspace where they're not the owner.

**What commonly breaks**

- **Slug collision** — the RPC returns SQLSTATE 23505. The endpoint maps this to 409. But if the RPC does something unexpected (e.g., a retry loop), the client sees a hang.
- **Reserved slug rejection** — the application layer checks against `RESERVED_SLUGS` before calling the RPC. If a slug is added to Next.js routes later (e.g., a new `/settings` page), old workspaces with slug `settings` are grandfathered in but the Zod validator must be updated. Inconsistency here = some slugs work in the DB but not through the API.
- **Atomicity** — the RPC does INSERT into `workspaces` then INSERT into `workspace_members`. Both must be in the same transaction. If the RPC body is modified and the transaction is accidentally split, a workspace can exist with no owner.
- **Plan default** — hardcoded to `'community'`. If the schema changes the default or adds a NOT NULL constraint on a new column, the RPC breaks. The RPC body is in a migration file, not in application code — it's easy to forget to update it.

**Dependencies**

- `bunkai_bootstrap_workspace` RPC (SECURITY DEFINER, plpgsql)
- `workspaces` table (slug unique constraint)
- `workspace_members` table (composite PK)
- Application-layer slug validation (Zod + RESERVED_SLUGS)

**What an experienced QA would check**

- Bootstrap with a valid slug → workspace created, user is owner with status 'active'. Query both tables directly.
- Bootstrap with a taken slug → 409. Verify no partial rows left behind.
- Bootstrap with a reserved slug (e.g., `api`) → rejected by Zod BEFORE the RPC is called.
- Bootstrap with edge-case slugs: 3 chars, 40 chars, leading hyphen (rejected), trailing hyphen (rejected), double hyphen, all numbers.
- After bootstrap, immediately GET `/api/v1/workspaces` — the new workspace must appear.
- Call the RPC directly (bypass the endpoint) with invalid slugs → verify constraint handling.

---

### 2.7 Team Invitation (HIGH)

**Why it matters**

Team growth depends on this flow. But more importantly, it's the SECOND place where token hashes are isolated from the main table — the same secret isolation pattern as PATs. An invite token is a bearer credential: anyone with the raw token can join the workspace with the role specified in the invite. If an attacker intercepts an invite URL, they gain access. If an invite is not properly revoked before acceptance, a former team member can re-use an old link.

**What commonly breaks**

- **Token shown once, never again** — if the inviter closes the response or the client crashes after POST, the token is lost. They must rotate (which resets `accepted_at` and `revoked_at`) and get a new token.
- **Email mismatch at acceptance** — the invitee's authenticated email must match the invite's email (case-insensitive). If the invite was sent to `User@Example.com` and the invitee signs in as `user@example.com`, the comparison must be case-insensitive. If it's not, the invite is unredeemable.
- **Expired invite derived status** — `status: 'expired'` is computed from `expires_at < now()`, not stored. If the comparison uses the wrong timezone or the server clock drifts, an invite could appear valid when it's expired (or vice versa).
- **Rotate clears all lifecycle fields** — `accepted_at`, `revoked_at`, `accepted_by_user_id` are set to NULL. If the rotate logic misses a field, the new invite carries stale state.
- **No DELETE policy** — revoked invites stay forever. This is intentional (audit trail), but means the invites table grows with every revoked/expired invite. Combine with no cron cleanup = unbounded growth.

**Dependencies**

- `workspace_invites` + `workspace_invite_secrets` tables
- `workspace_members` table (upsert on acceptance)
- `lib/api/invite-tokens.ts` (token generation + SHA-256)
- RBAC: only admins/owners can issue invites (RLS policy)

**What an experienced QA would check**

- Invite an email → raw token returned once. Verify SHA-256 stored in `workspace_invite_secrets`. Verify token prefix NOT stored in main table (unlike PATs).
- Accept invite with correct token and matching email → member row created with correct role and `status = 'active'`. Invite row shows `accepted_at`.
- Accept with wrong email → 403. Invite row unchanged.
- Accept after expiry (7 days + 1 second) → 409 "expired". Invite row unchanged.
- Accept after revocation → 409 "revoked".
- Accept twice with same token → 409 "already accepted" on second attempt.
- Rotate token on an already-accepted invite → lifecycle fields cleared, new token returned, old token invalidated.
- Non-admin attempts to issue invite → RLS rejection (403).
- Verify invite acceptance works when the invitee's email differs only in case.

---

### 2.8 Data Integrity — Atomic Child-Row Replace (HIGH)

**Why it matters**

The `bunkai_save_atc` RPC uses a DELETE-all-children-then-INSERT approach for steps, assertions, and AC anchors. This is transactional — if anything fails, everything rolls back. But the failure is all-or-nothing: the user gets `{ ok: false }` with no indication of which child row caused the problem. Worse, between the DELETE and INSERT, there's a microsecond where the ATC has zero steps. If a read query hits that window (unlikely in a single-statement RPC, but worth understanding), it sees an empty ATC.

**What commonly breaks**

- **Position uniqueness violation** — `atc_steps` has `UNIQUE(atc_id, position)`. If the client sends two steps with the same position, the INSERT fails and the entire save rolls back. The previously saved steps are restored (from the transaction rollback), but the user's new edits are lost.
- **`user_story_id` FK violation** — if the client sends a `user_story_id` that doesn't exist or belongs to a different project, the FK constraint fires. Rollback. User's edits lost.
- **`layer` CHECK constraint** — only `'UI'`, `'API'`, `'Unit'`. If client sends `'E2E'`, CHECK constraint fires. Rollback.
- **`version` bump on every save** — even if nothing changed. This is by design (future optimistic locking), but means the version counter increments indefinitely. No overflow check.
- **`tsv` trigger runs on every save** — if the title or tags changed, the GIN index is updated. This is a write overhead on every save, even if only steps were modified.

**Dependencies**

- `bunkai_save_atc` RPC (SECURITY INVOKER)
- `atcs`, `atc_steps`, `atc_assertions`, `atc_acceptance_criteria` tables
- `atcs_set_updated_at` trigger
- `atcs_refresh_tsv` trigger

**What an experienced QA would check**

- Save with duplicate step positions → rollback, verify old data intact, verify error message is user-readable.
- Save with invalid `layer` → rollback, clear error.
- Save with `user_story_id` that doesn't exist → rollback, clear FK error, not a raw Postgres code.
- Save that modifies only steps (title unchanged) → verify `version` bumps, `updated_at` changes, `tsv` is NOT rebuilt (optimization — currently it IS rebuilt, flag if performance-critical).
- Save while another session is reading the same ATC → verify the reader never sees zero steps (transaction isolation).

---

## 3. State Machines That Matter

Only state machines with financial, operational, or security impact are covered here. Cosmetic states are skipped.

### 3.1 ATC Status (`unrun → running → pass/fail/blocked`, etc.)

**Why it matters**: The ATC status is the primary signal of test health. A `pass` that should be `fail` means a broken test is hiding regressions. A `blocked` that should be `running` means a test is silently skipped. The execution engine doesn't exist yet (discovery gap G1), so ALL status transitions are manual in MVP. That makes status integrity purely a data validation problem — but the moment execution is automated, status becomes the trigger for CI gating, deployment decisions, and compliance reports.

**Transitions most likely to break**:
- `running → pass/fail/blocked` — the execution engine (future) must atomically set status AND record results. If the status update succeeds but the result recording fails, the ATC appears `pass` with no evidence.
- `skipped → running` — re-executing a skipped test should clear the skip reason. If not, the test runs but the UI still shows "skipped because..."
- Direct status mutation bypassing the state machine — the `status` column is a CHECK-constrained enum. Nothing prevents a direct UPDATE from `unrun` to `fail` without going through `running`. The application layer should gate this; currently it does not (all status changes are manual).

**How corruption would be detected**: query `atcs WHERE status = 'running' AND updated_at < now() - INTERVAL '1 hour'` — these are stuck executions. Query `atcs WHERE status IN ('pass','fail') AND version = 0` — these were never executed but show a terminal status.

### 3.2 Workspace Member Status (`invited → active → suspended`, etc.)

**Why it matters**: Member status gates ALL data access. `bunkai_is_workspace_member` checks `status = 'active'`. If a suspended member still passes the RLS check, they retain access after suspension — a security incident. If an invited member (not yet accepted) can somehow access workspace data, the invite token becomes an unnecessary formality.

**Transitions most likely to break**:
- `active → suspended` — the `workspace_members` UPDATE must commit. If it fails silently (RLS misconfiguration?), the admin sees "suspended" in the UI but the member still has access.
- `invited → active` — the invite acceptance upserts into `workspace_members`. If the upsert matches on `(workspace_id, user_id)` and the role from the invite differs from the existing role, which wins? The upsert should use the invite's role.
- `suspended → active` — reinstatement must restore the original role, not default to `member`.
- `expired` is a DERIVED status — it's computed from `expires_at < now()`. No DB column. If the computation and the RLS check disagree, an expired invite appears valid.

**Forbidden transitions to guard**: `active → invited` (demoting a member back to pending), `suspended → invited` (bypassing reinstatement), any transition from `revoked` (terminal state).

**How corruption would be detected**: query `workspace_invites WHERE accepted_at IS NOT NULL AND revoked_at IS NOT NULL` — these are contradictory states. Query `workspace_members WHERE status = 'active' AND user_id NOT IN (SELECT id FROM auth.users)` — orphaned memberships.

### 3.3 PAT Lifecycle (`active → revoked | expired`)

**Why it matters**: PATs are bearer tokens. A revoked PAT that still authenticates is a security incident. An expired PAT that still works means the expiry mechanism is broken. Both are evaluated in the bearer middleware at request time — there's no cron job flipping a status column. If the middleware has a bug in the evaluation order (`revoked_at` check before `expires_at`? Or the other way?), edge cases around exactly-at-expiry timestamps can go wrong.

**Transitions most likely to break**:
- `active → revoked` — the PATCH sets `revoked_at = now()`. The bearer middleware checks `revoked_at IS NULL AND (expires_at IS NULL OR expires_at > now())`. If the middleware uses `revoked_at IS NOT NULL` instead of `IS NULL`, the logic is inverted.
- `active → expired` — this is evaluated at request time. No row mutation. If the server clock and the database clock disagree (e.g., server is 5 minutes ahead), a token that appears expired to the middleware might still be within `expires_at` according to the DB.
- A token that is both revoked AND expired — `revoked_at` wins (checked first). But the audit trail should reflect both.

**How corruption would be detected**: query `access_tokens WHERE revoked_at IS NULL AND expires_at < now() - INTERVAL '1 day'` — expired tokens that should have stopped working. Attempt to authenticate with a known-revoked token — must return 401.

---

## 4. Silent Killers — Automated Processes

These are database triggers, RPC functions, and background processes that fail WITHOUT visible UI feedback. Users don't see an error — they see stale data, missing search results, or incorrect timestamps, and they may never notice.

### 4.1 `atcs_refresh_tsv` — Full-Text Search Vector Maintenance

- **What it does**: BEFORE INSERT OR UPDATE OF title, tags ON atcs — rebuilds the `tsv` tsvector column from `title` + `tags` for PostgreSQL full-text search.
- **Which flow depends on it**: B3 (ATC Authoring) — the ATC search UI relies on the GIN index over `tsv`.
- **What breaks if it fails**: New or updated ATCs are invisible to full-text search. Users search for a test they just created and get zero results. They assume the save failed, re-create the ATC, and now have duplicates. No error anywhere — the save succeeds, the search is just blind to the new row.
- **How failure is detected today**: None. No monitoring on trigger execution. No alert if `tsv` is NULL for recently updated rows.
- **Recommended QA strategy**: After every ATC save in E2E tests, search for the ATC by its exact title and by a tag. Assert it appears in results. Also add a synthetic DB probe: `SELECT COUNT(*) FROM atcs WHERE tsv IS NULL` — should always return 0.

### 4.2 `atcs_set_updated_at` — Timestamp Auto-Update

- **What it does**: BEFORE UPDATE ON atcs — sets `new.updated_at := now()`.
- **Which flow depends on it**: B3 (ATC Authoring) — `updated_at` is used for sorting (recently modified first), cache invalidation, and audit trail.
- **What breaks if it fails**: `updated_at` is stale. The ATC list shows the wrong "last modified" time. If any cache layer uses `updated_at` for invalidation, stale data is served. If the activity log correlates by timestamp, events appear out of order.
- **How failure is detected today**: None. No comparison between `updated_at` and the actual save time.
- **Recommended QA strategy**: In E2E tests, capture `Date.now()` before saving an ATC, then assert that `updated_at` on the saved row is >= the captured time. For integration tests, update an ATC and verify `updated_at` changed from its previous value.

### 4.3 `idempotency_keys` — Expiry Without Cleanup

- **What it does**: Stores idempotency keys for POST endpoints with a 24-hour TTL. Prevents double-submit. No cron job purges expired rows.
- **Which flow depends on it**: All POST endpoints (workspace creation, invite issuance, PAT creation, etc.).
- **What breaks if it fills up**: The `idempotency_keys` table grows unboundedly. The `(user_id, endpoint, key)` unique index bloats. Query performance degrades. In extreme cases, the table hits the Supabase disk quota and writes fail — but the failure is a DB error, not a clear "idempotency table full" message.
- **How failure is detected today**: None. No row count monitoring. No cron cleanup.
- **Recommended QA strategy**: Seed `idempotency_keys` with a known key near expiry. Verify the POST endpoint with the same key returns the cached response before expiry and processes normally after expiry. Periodically query row count and alert if it exceeds a threshold.

### 4.4 RLS Helper Functions — Silent Policy Failure

- **What it does**: Four SECURITY DEFINER functions evaluate workspace membership for RLS policies. If any function returns NULL or FALSE incorrectly, queries silently return zero rows instead of data the user should see.
- **Which flow depends on it**: Every flow. Every table. Every query.
- **What breaks if it fails**: A user sees an empty project list. The module tree is blank. ATCs are missing. No error — just emptiness. The user assumes the system is empty, not that the RLS check is broken.
- **How failure is detected today**: None. No integration test that verifies RLS returns the correct rows for a known user/workspace pair.
- **Recommended QA strategy**: A dedicated RLS test suite: for each table, as each role (viewer, member, admin, owner, unauthenticated), verify SELECT/INSERT/UPDATE/DELETE returns the expected rows (or is rejected). This is a matrix of 20 tables × 4 roles × 4 operations — automate it.

---

## 5. External Integrations — Failure Points

### 5.1 Supabase (GoTrue Auth + PostgreSQL)

| Concern | Detail |
|---|---|
| **Which flows stop** | All of them. Supabase is the sole auth provider and database. No fallback. |
| **Critical timeouts** | GoTrue OTP generation: typically < 500ms. JWT verification: < 50ms. PostgREST queries: variable (5ms–2s depending on query complexity). |
| **Acceptable degradation** | If PostgreSQL is up but GoTrue is down: existing sessions (JWT not yet expired) continue to work. New logins fail. If both are down: app is dead. |
| **Known quirks** | GoTrue rate-limiting (429) is opaque — no visibility into current rate-limit state. PostgREST connection pooling via PgBouncer can exhaust connections under high concurrency (Vercel serverless scales horizontally, but Supabase connection pool is finite). `service_role` bypasses RLS — any bug in admin client usage is a full data breach. |

### 5.2 Resend (Email Delivery)

| Concern | Detail |
|---|---|
| **Which flows stop** | B1 (magic-link delivery) and B2 (invite email). Currently NOT active in MVP — emails are logged to stdout or returned in API responses. |
| **Critical timeouts** | Resend API: typically < 2s. If down, GoTrue still generates the OTP — the user just never receives it. |
| **Acceptable degradation** | In MVP: no degradation (email not used). When active: magic-link login breaks entirely if Resend is down. Invites still work if the inviter copies the `accept_url` from the API response manually. |
| **Known quirks** | Sandbox vs prod drift: Resend test mode has different rate limits, different email validation, and no actual delivery. Test magic-link flows by extracting OTP from Supabase (`admin.generateLink`) instead of waiting for email. |

### 5.3 Vercel (Hosting + Edge Middleware)

| Concern | Detail |
|---|---|
| **Which flows stop** | All. Vercel is the sole hosting platform. |
| **Critical timeouts** | Serverless function timeout: 10s (Hobby), 60s (Pro). Edge middleware: ~1s. |
| **Acceptable degradation** | If a deployment fails, Vercel keeps the last successful deployment serving. Instant rollback is available. |
| **Known quirks** | Cold starts on serverless functions add 200ms–2s latency for the first request after inactivity. Environment variables are cached at deploy time — changing them requires a re-deploy. |

### 5.4 Jira (External Issue Tracker — Passive)

| Concern | Detail |
|---|---|
| **Which flows stop** | None. Jira integration is passive — two nullable columns on `user_stories`. No active sync. |
| **Critical timeouts** | N/A |
| **Acceptable degradation** | Full functionality without Jira. External links are cosmetic. |
| **Known quirks** | `external_id` and `external_url` have no format validation. A user can type anything. If/when active sync is implemented, malformed external IDs will cause integration failures. |

---

## 6. Dependency Cascade Between Flows

The most critical chain in the system — if ANY link breaks, the downstream effects cascade:

```
Magic-Link Login ──► Workspace Bootstrap ──► Module Tree ──► ATC Authoring ──► Full-Text Search
      │                      │                     │                │                  │
      ▼                      ▼                     ▼                ▼                  ▼
 If this fails:        If this fails:        If this fails:   If this fails:     If this fails:
 Zero users can        New users stuck       Users can't       Core value         ATCs are
 authenticate.         at onboarding         navigate to       prop is dead.      unfindable.
 Every flow gated.     forever.              their tests.      No workaround.     Search UI is
                                                                                  broken silently.
```

Secondary chain — CI/CD automation:

```
Headless Signup ──► PAT Mint ──► Bearer Auth ──► API Call (GET /atcs, etc.)
      │                 │              │                │
      ▼                 ▼              ▼                ▼
 If this fails:    If this fails:  If this fails:  If this fails:
 CI can't create   CI has no       CI gets 401     Automation can't
 service accounts. token.          on every call.  read test data.
```

Tertiary chain — team growth:

```
Invite Issued ──► Invite Accepted ──► Member Active ──► RLS Gates All Queries
      │                 │                    │                    │
      ▼                 ▼                    ▼                    ▼
 If this fails:    If this fails:       If this fails:       If this fails:
 Team can't grow.  Invitee can't join.  New member has       RLS is the gate
                                       no access even        for everything.
                                       though "active."
```

The cascade lesson: testing auth in isolation tells you auth works. Testing ATC authoring with a pre-seeded user tells you the editor works. But the onboarding → workspace → tree → ATC → search chain is where real users live. A bug in `bunkai_bootstrap_workspace` that sets `status = 'invited'` instead of `'active'` won't break the bootstrap test (it checks for the row), but it WILL break the ATC authoring test that follows (RLS rejects the user). End-to-end flow tests that walk the full chain catch these cascading failures.

---

## 8. Edge Cases Developers Commonly Forget

Grouped by theme, with the specific Bunkai flow most at risk.

### Concurrency
- **Two users saving the same ATC simultaneously** — Flow B3. Last write wins. No merge, no conflict detection. One user's changes are silently discarded.
- **Two users accepting the same invite simultaneously** — Flow B2. The upsert on `workspace_members` and the `accepted_at` check on `workspace_invites` must be atomic. If not, both succeed and one overwrites the other.
- **PAT mint + immediate revocation race** — Flow B4. If revocation happens between the INSERT into `access_tokens` and the INSERT into `access_token_secrets`, the token is created but missing its hash. Bearer middleware rejects it. The token appears in the user's list but doesn't work.

### Data Limits
- **Module tree depth exactly 6** — Flow B3 / FR-008. The CHECK constraint blocks depth 7. But depth 6 with 100 children per level = 1 trillion nodes. The recursive CTE in `buildModuleTree()` has no limit on total nodes, only depth. A malicious or buggy client could build a tree that crashes the server on render.
- **ATC steps count** — Flow B3. The child-row replace strategy DELETEs all steps and re-INSERTs. There's no limit on step count. A single ATC with 10,000 steps could timeout the RPC or exceed the PostgREST request body limit.
- **`idempotency_keys` TTL boundary** — 24h. A key submitted at 23:59:59 then re-submitted at 00:00:01 should be treated as a new request. If the comparison uses `<=` instead of `<`, the window is off by one second.

### Timezone / DST
- **`expires_at` on PATs and invites** — stored as `timestamptz`. If the client sends `expires_in_days` and the server computes `expires_at = now() + N days` across a DST transition, the actual duration can be 23h or 25h, not 24h × N.
- **`last_used_at` on PATs** — updated on every authenticated request. For idle detection: "tokens not used in 90 days." DST edge cases make this off by ±1 hour.

### Permission Boundaries
- **`viewer` role boundary** — Flow B3 (ATC), all write endpoints. Viewer has SELECT on all tables but INSERT/UPDATE/DELETE denied by RLS. Every endpoint must verify this. A single endpoint missing the RLS check = viewer can write.
- **Owner transfer** — Flow B1. What happens when the workspace owner leaves? Currently no transfer mechanism. The `owner_user_id` FK on `workspaces` has no cascade behavior. If the owner's `auth.users` row is deleted, the workspace has a dangling FK.
- **PAT scoped to `workspace_id = NULL`** — Flow B4/B6. A global PAT grants access to ALL workspaces the user belongs to. If the user is removed from a workspace but the PAT was issued before removal, does the bearer middleware re-check membership? Or does the PAT's workspace_id=NULL bypass the check?

### Orphaned States
- **ATC with no AC anchors** — Flow B3. The anchoring moat is application-layer only (G4). A direct API call or a race condition could create an ATC with zero `atc_acceptance_criteria` rows. The UI might handle this gracefully, but the data model allows it.
- **`workspace_members` row with no matching `auth.users`** — Flow B2. If a user is deleted from Supabase Auth after accepting an invite, the `workspace_members` row remains. RLS helpers query `auth.uid()` which no longer matches. The row is orphaned and takes up space in the unique index.
- **`access_token_secrets` row with no matching `access_tokens`** — Flow B4. If the `access_tokens` row is somehow deleted (currently no DELETE policy, but `service_role` can do anything), the secret row is orphaned. The bearer middleware's JOIN fails and the token can't authenticate.

### Idempotency
- **Idempotency key reuse after expiry** — 24h TTL. A key used on day 1, then re-used on day 3, should process as a new request. If the cleanup doesn't purge expired keys, the stale response from day 1 is returned on day 3.
- **Concurrent requests with the same idempotency key** — the first request locks the key (status = `pending`). The second request must wait and return the first request's cached response. If the locking mechanism is not atomic, both requests proceed and one overwrites the other's response.

---

## 9. Pre-Release Checklist

Priority-ordered. CRITICAL items first, then HIGH. Each line is a single verification. No test case IDs — those live in the TMS.

1. Verify magic-link login works end-to-end: email submission → link click → session established → redirect to `/projects`.
2. Verify magic-link endpoint returns `{ ok: true }` for non-existent emails (no user enumeration).
3. Verify the `next` redirect parameter CANNOT produce an open redirect to an external domain.
4. Verify that as `qa_inspector_ro`, SELECT on `access_token_secrets`, `magic_link_token_secrets`, and `workspace_invite_secrets` returns zero rows or permission denied.
5. Verify that as a member of Workspace A, SELECT on Workspace B's projects, modules, and ATCs returns zero rows (multi-tenancy isolation).
6. Verify ATC save is atomic: create an ATC with steps, assertions, and AC anchors. Read all 5 tables directly — confirm data consistency.
7. Verify that a `viewer` role cannot INSERT, UPDATE, or DELETE on any table.
8. Verify workspace bootstrap creates both the workspace row AND the owner membership in a single transaction (no partial state).
9. Verify headless signup creates a user AND mints a working PAT in a single request. Use the PAT to call `/api/v1/me`.
10. Verify signin with wrong password returns uniform 401 — no distinction between "wrong password" and "user not found."
11. Verify PAT revocation: after PATCH `revoked: true`, the bearer middleware rejects the token on the next request.
12. Verify invite acceptance: create invite, accept with correct token + matching email, verify member row exists with correct role and `status = 'active'`.
13. Verify full-text search: create an ATC with a unique title, search for it by title and by tag, verify it appears in results.
14. Verify that a suspended member cannot access workspace data (RLS rejects).
15. Verify that deleting a user story with linked ATCs is rejected by the ON DELETE RESTRICT constraint.

---

## 10. What Is NOT in This Plan

Explicit delegation to stop scope creep:

- Flow-level diagrams and state-machine transition tables → `.context/business/business-data-map.md`
- Feature catalog, CRUD matrix, feature flags → `.context/business/business-feature-map.md` (not yet generated)
- API endpoint inventory / contracts → `bun run api:sync` + `/business-api-map` (when available)
- Detailed test case definitions and traceability → TMS (see `/test-documentation`)
- Sprint-level execution order → `.context/reports/SPRINT-{N}-TESTING.md` (see `/sprint-testing`)
- Entity-level descriptions and business rules → `.context/business/domain-glossary.md`
- Infrastructure setup, CI/CD configuration, environment variables → `.context/infrastructure/infrastructure.md`
- Functional specifications and validation rules → `.context/SRS/functional-specs.md`
- Architecture diagrams, component responsibilities, data flow → `.context/SRS/architecture.md`
- Per-endpoint request/response schemas → `lib/types.ts` + OpenAPI spec at `/api/docs`

---

## 11. Discovery Gaps

Gaps identified during plan generation that could not be grounded in existing context files.

### Gaps from source analysis

- **G1 — ATC Execution Engine**: The `atcs.status` field supports execution states (`running`, `pass`, `fail`, `blocked`) but no execution engine exists. All status changes are manual in MVP. When execution is implemented, the entire ATC status state machine needs re-testing.
- **G4 — Anchoring Moat is Application-Layer**: The requirement "ATC must reference at least one AC" is enforced in client-side validation and the application layer, not via a database constraint. An ATC with zero AC links is allowed at the database level. This is flagged as future work in Migration 0007.
- **G5 — Resend Email Not Active**: Magic-link emails and invite emails are not being sent. The API returns the link directly or logs it to stdout. When Resend goes live, the entire auth and invite UX changes — these flows must be re-tested with real email delivery.
- **G9 — `updated_at` Triggers Inconsistent**: Only `atcs` has an auto-update trigger. `feature_flags` and `user_view_state` have `updated_at` columns but no triggers. Stale timestamps on those tables won't break anything critical, but the inconsistency is a trap for future developers.

### Gaps from missing context

- **The feature-map was not available at generation time.** This plan reflects `business-data-map.md` only. Angles missed: CRUD-coverage gaps per feature, feature-flag risk assessment, per-feature QA-relevance tagging, feature-to-flow mapping. Run `/business-feature-map` and re-run `/master-test-plan` for the complete picture.

### Gaps requiring product/DBA input

- Workspace deletion strategy: soft-delete with `deleted_at` or permanent removal? No DELETE endpoint exists for workspaces. This affects test data cleanup strategy.
- Workspace plan tiers (`community`/`cloud`/`enterprise`): the schema has the column but no feature-gating logic. Are there plan-dependent behaviors that need per-tier testing?
- Module tree circular reference guard: `buildModuleTree()` has no cycle detection. If a circular reference exists in the data (A.parent = B, B.parent = A), the tree output is logically broken with no error. Is a cycle-prevention constraint planned?
- Jira integration scope: `external_id`/`external_url` are passive today. When active sync is implemented, the integration becomes a new external dependency with its own failure modes.

---

*End of Master Test Plan. Next: feed CRITICAL and HIGH items into `/test-documentation` for TMS test case authoring, then `/test-automation` for KATA-compliant E2E and API test implementation.*
