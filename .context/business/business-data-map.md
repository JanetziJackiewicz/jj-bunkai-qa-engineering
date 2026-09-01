# Business Data Map — Bunkai TMS

```
+=========================================================================================+
|                                                                                         |
|   ██████╗ ██╗   ██╗███╗   ██╗██╗  ██╗ █████╗ ██╗                                        |
|   ██╔══██╗██║   ██║████╗  ██║██║ ██╔╝██╔══██╗██║                                        |
|   ██████╔╝██║   ██║██╔██╗ ██║█████╔╝ ███████║██║                                        |
|   ██╔══██╗██║   ██║██║╚██╗██║██╔═██╗ ██╔══██║██║                                        |
|   ██████╔╝╚██████╔╝██║ ╚████║██║  ██╗██║  ██║██║                                        |
|   ╚═════╝  ╚═════╝ ╚═╝  ╚═══╝╚═╝  ╚═╝╚═╝  ╚═╝╚═╝                                        |
|                                                                                         |
|   Bunkai (分解) — "analysis / decomposition"                                             |
|   Multi-Tenant Test Management System for Acceptance Test Cases                         |
|                                                                                         |
|   Stack: Next.js 15 + Supabase + TypeScript + Tailwind                                  |
|   Source: upex-bunkai-tms                                                               |
|   Branching strategy: solo-main (main only, no staging)                                |
|                                                                                         |
+=========================================================================================+
```

---

## 1. Executive Summary

Bunkai is a multi-tenant Test Management System purpose-built for authoring, organizing, and executing Acceptance Test Cases (ATCs). Its core thesis: traceable acceptance tests that bridge business requirements (user stories, acceptance criteria) and automated test execution should live inside the development workflow — not in an isolated QA silo.

The system models the full chain from business intent to verifiable test artifact: Workspace → Project → Module (tree) → UserStory → AcceptanceCriterion → ATC (with steps + assertions). An ATC cannot exist without being anchored to at least one Acceptance Criterion (the "anchoring moat"), ensuring every test is traceable to a business requirement. The `user_stories` table carries `external_id`/`external_url` fields to link back to Jira issues, closing the loop between the issue tracker and the test layer.

Bunkai supports three authentication modalities — magic-link login for interactive users, Personal Access Tokens (PATs) for CI/CLI automation, and headless signin/signup API endpoints for programmatic access. All data access is governed by Row-Level Security (RLS) that resolves tenancy through SECURITY DEFINER helper functions, and secret material (token hashes, invite hashes, IP hashes) is isolated in service_role-only sibling tables so QA inspector roles can read operational data without exposure to credential material.

### 1.1 Main Actors

```
+----------------------------+  +----------------------------+  +----------------------------+
|       WORKSPACE OWNER      |  |       WORKSPACE MEMBER     |  |       AUTOMATION AGENT     |
|                            |  |                            |  |                            |
| - Creates workspace        |  | - Browses module tree      |  | - Authenticates via PAT    |
| - Invites members          |  | - Authors ATCs             |  | - Executes ATC batches     |
| - Assigns roles            |  | - Edits steps/assertions   |  | - Reports results to CI    |
| - Issues PATs              |  | - Anchors ATCs to ACs      |  | - Operates via CLI/API     |
| - Manages invites          |  | - Runs tests               |  |                            |
| - Full workspace control   |  | - Views stories            |  |                             |
+----------------------------+  +----------------------------+  +----------------------------+
             |                              |                              |
             v                              v                              v
+----------------------------+  +----------------------------+  +----------------------------+
|      WORKSPACE ADMIN       |  |      WORKSPACE VIEWER       |  |      UNAUTHENTICATED       |
|                            |  |                            |  |                            |
| - Invites members          |  | - Read-only access to       |  | - Login via magic link     |
| - Manages member roles     |  |   projects, modules,        |  | - Accept invite link       |
| - Issues PATs              |  |   stories, ATCs             |  | - No workspace data access |
| - Author ATCs              |  | - Cannot create/edit        |  |                            |
+----------------------------+  +----------------------------+  +----------------------------+
```

### 1.2 Value Proposition by Actor

| Actor | Value |
|---|---|
| QA Engineer | Traceable acceptance tests anchored directly to business requirements. Single source of truth for what "done" means. |
| Engineering Manager | Visibility into test coverage per module/story. Knows which ACs are covered by which ATCs. |
| CI/CD Pipeline | Headless auth via PAT to execute tests on every deploy. No UI dependency for running tests. |
| Product Owner | User stories with linked ATCs that become living documentation of acceptance criteria. |
| Platform Architect | Secret isolation by default. QA roles can inspect data without seeing credentials. Multi-tenant from day one. |

---

## 2. Entity Map

### 2.1 Entity Relationship Diagram

```
+====================+       +====================+       +====================+
|    WORKSPACES      |       |   WORKSPACE_MEMBERS |       |       USERS         |
|                    |       |                    |       |   (auth.users)      |
| id (PK)            |       | workspace_id (PK)  |       |                    |
| slug (UNIQUE)  ----|----->>| user_id (PK)    ---|------>| id (PK)            |
| name               |       | role (ENUM)        |       | email              |
| owner_user_id (FK)-|--+    | status (ENUM)      |       +====================+
| plan (ENUM)        |  |    | joined_at          |
| created_at         |  |    +====================+
+====================+  |
                         |    +====================+       +====================+
                         |    |     PROJECTS        |       |      MODULES       |
                         |    |                     |       |                    |
                         +--->| id (PK)             |       | id (PK)            |
                              | workspace_id (FK) --|----->>| project_id (FK)     |
                              | slug (UNIQUE)       |       | parent_module_id   |
                              | name                |       | path (UNIQUE)      |
                              | description         |       | name               |
                              | created_at          |       | position           |
                              +====================+       | created_at         |
                                       |                   +====================+
                                       |                           |
                                       |                           |
                                       v                           v
                              +====================+       +====================+
                              |   USER_STORIES      |       |       ATCS         |
                              |                     |       |                    |
                              | id (PK)             |       | id (PK)            |
                              | module_id (FK)  ----|------>| project_id (FK)     |
                              | title               |       | module_id (FK)      |
                              | description         |       | user_story_id (FK)  |
                              | external_id         |       | slug (UNIQUE)       |
                              | external_url        |       | title               |
                              | created_at          |       | layer (ENUM)        |
                              +====================+       | version             |
                                       |                   | status (ENUM)       |
                                       |                   | tags                |
                                       v                   | tsv (tsvector)      |
                              +====================+       | created_at/updated_at|
                              | ACCEPTANCE_CRITERIA |       +====================+
                              |                     |            |     |     |
                              | id (PK)             |            |     |     |
                              | user_story_id (FK)--|--+         |     |     |
                              | title               |  |         |     |     |
                              | description         |  |         |     |     |
                              | position (UNIQUE)   |  |         v     v     v
                              | created_at          |  |   +--------+ +--------+ +---------------------+
                              +====================+  |   |  STEPS | |ASSERTS | | ATC_ACCEPTANCE_CRIT |
                                     |                |   +--------+ +--------+ +---------------------+
                                     |                |   |atc_id  | |atc_id  | |atc_id (PK)          |
                                     |                +-->|position| |position| |acceptance_criterion_ |
                                     |                    |content | |content |  id (PK)              |
                                     |                    |input   | +--------+ +---------------------+
                                     |                    |expected|
                                     +--------------------+--------+


+====================+   +==========================+   +=====================+
|   ACCESS_TOKENS    |   |  ACCESS_TOKEN_SECRETS    |   |   WORKSPACE_INVITES  |
|                    |   |                          |   |                      |
| id (PK)            |   | token_id (PK, FK)        |   | id (PK)              |
| user_id (FK)       |   | hash                     |   | workspace_id (FK)    |
| workspace_id (FK)  |   |                          |   | email                |
| name               |   | (service_role only)      |   | role (ENUM)          |
| token_prefix       |   +==========================+   | token_hash (legacy)  |
| scopes             |                                  | invited_by_user_id   |
| expires_at         |   +==========================+   | created_at           |
| revoked_at         |   |  WORKSPACE_INVITE_SECRETS |   | expires_at (7-day)   |
| last_used_at       |   |                          |   | accepted_at          |
| created_at         |   | invite_id (PK, FK)       |   | accepted_by_user_id  |
+====================+   | token_hash               |   | revoked_at           |
                          |                          |   +=====================+
                          | (service_role only)      |
                          +==========================+

+==========================+   +==========================+   +=====================+
|   MAGIC_LINK_TOKENS       |   | MAGIC_LINK_TOKEN_SECRETS  |   |   IDEMPOTENCY_KEYS   |
|                           |   |                           |   |                      |
| id (PK)                   |   | magic_link_token_id       |   | id (PK)              |
| email                     |   | token_hash (UNIQUE)       |   | workspace_id (FK)    |
| token_hash (legacy)       |   | ip_hash                   |   | user_id (FK)         |
| issued_at                 |   |                           |   | endpoint             |
| expires_at (1-hour TTL)   |   | (service_role only)       |   | key                  |
| consumed_at               |   +==========================+   | request_hash         |
| ip_hash (legacy)          |                                  | status (ENUM)        |
| user_agent                |                                  | response_snapshot    |
+==========================+                                  | response_status      |
                                                               | created_at           |
+=====================+   +=====================+              | expires_at (24h TTL)  |
|    ACTIVITY_LOG     |   |    FEATURE_FLAGS     |              +=====================+
|                     |   |                      |
| id (PK)             |   | id (PK)              |   +=====================+
| workspace_id (FK)   |   | key                  |   |   USER_VIEW_STATE    |
| actor_user_id (FK)  |   | scope (ENUM)         |   |                      |
| entity_type         |   | workspace_id (FK)    |   | user_id (PK)         |
| entity_id           |   | enabled              |   | project_id (PK)      |
| action              |   | payload (JSONB)      |   | view_kind (PK)       |
| payload (JSONB)     |   | created_at/updated_at|   | state (JSONB)        |
| created_at          |   +=====================+   | updated_at           |
+=====================+                              +=====================+
```

### 2.2 Entity Table — Business Role

| Entity | Table | Business Role | Why It Exists |
|---|---|---|---|
| Workspace | `public.workspaces` | Multi-tenant boundary | Every downstream row resolves tenancy by walking back to a workspace_id. Isolates data between organizations. |
| Workspace Member | `public.workspace_members` | RBAC join table | Determines who can see/do what within a workspace. Role (viewer/member/admin/owner) gates write operations; status (active/invited/suspended) gates all access. |
| Project | `public.projects` | App-under-test container | Groups modules, stories, and ATCs for a single application. The scoping unit for test suites. |
| Module | `public.modules` | Hierarchical test organizer | Self-referential tree (max depth 6) using materialized `path`. Organizes stories and tests into navigation structure. |
| User Story | `public.user_stories` | Business requirement | The unit of business intent. Links to Jira via external_id/url. Parent of acceptance criteria. |
| Acceptance Criterion | `public.acceptance_criteria` | Verifiable condition | Each story has N sortable ACs. The anchor point for ATCs — an ATC must reference at least one AC. |
| ATC | `public.atcs` | The core test case | Acceptance Test Case with steps, assertions, layer (UI/API/Unit), status, and full-text search. The primary work product. |
| ATC Step | `public.atc_steps` | Individual test action | Ordered steps with content, input_data, and expected output. Owned by a single ATC. |
| ATC Assertion | `public.atc_assertions` | Verification statement | Ordered assertions per ATC. The "then" in "given-when-then". |
| ATC-AC Link | `public.atc_acceptance_criteria` | M:N anchor | Bridges ATCs to ACs. The anchoring moat — no orphan ATCs allowed. |
| Access Token | `public.access_tokens` | PAT for automation | Personal Access Tokens for CI/CLI. Stores prefix (for O(1) lookup), scope, expiry. |
| Access Token Secret | `public.access_token_secrets` | PAT credential isolation | SHA-256 of PAT secret. service_role only. Isolated from QA reads. |
| Workspace Invite | `public.workspace_invites` | Team invitation | Email-based invitation with 7-day expiry. Role assigned at invite time. |
| Invite Secret | `public.workspace_invite_secrets` | Invite token isolation | SHA-256 of invite token. service_role only. |
| Magic Link Token | `public.magic_link_tokens` | OTP audit trail | Bunkai-specific replay-guard for magic-link auth. 1-hour TTL. |
| Magic Link Secret | `public.magic_link_token_secrets` | OTP credential isolation | Token hash + IP hash. service_role only. |
| Idempotency Key | `public.idempotency_keys` | POST replay protection | Prevents double-submit for POST endpoints. SHA-256 of payload. 24h TTL. |
| Activity Log | `public.activity_log` | Audit trail | Immutable action log. Writes via service_role middleware. Readers are workspace members. |
| Feature Flag | `public.feature_flags` | Gradual rollout | Scoped (global/workspace). Workspace overrides global at app layer. |
| User View State | `public.user_view_state` | UI persistence | Per-user, per-project, per-view_kind JSONB blob. Saves tree expansion, editor state, etc. |

### 2.3 Key Relationship Narrative

The tenancy chain flows strictly one way: **Workspace** owns **Projects**, Projects own **Modules** (tree) and **ATCs**, Modules own **User Stories**, Stories own **Acceptance Criteria**, and ATCs link to ACs via the M:N **atc_acceptance_criteria** table. Every child table resolves its workspace by walking through the chain — no table carries a redundant `workspace_id` except `projects`, which is the canonical workspace resolver for everything below it.

**Users** exist in `auth.users` (Supabase-managed). Membership is expressed through `workspace_members`, which joins a user to a workspace with a role and status. This row is the gate: every SELECT/mutation policy across all 20 tables ultimately checks whether `auth.uid()` has an active membership row for the relevant workspace.

**Secrets are split**: `access_tokens`, `magic_link_tokens`, and `workspace_invites` have 1:1 sibling tables (`*_secrets`) that hold credential hashes. The main tables are readable by QA inspector roles; the secret tables are restricted to `service_role`. This design emerged from Migration 0011-0012 as a deliberate security property — you cannot hide a column from a role that has table-level SELECT, so you move the column to a separate table and revoke access.

---

## 3. Business Flows

### 3.1 Flow B1 — User Onboarding (Magic-Link Login + Workspace Creation)

```
+--------------+     +------------------+     +-----------------+     +-------------------+
|  User visits |     |  POST /api/v1/   |     |  Supabase Auth   |     |  Magic Link sent  |
|  /login      |---->|  auth/magic-link |---->|  GoTrue sends    |---->|  to email (Resend |
|  enters email|     |  { email }       |     |  OTP magic link  |     |  in production)   |
+--------------+     +------------------+     +-----------------+     +-------------------+
                                                                              |
                                                                              v
+--------------+     +------------------+     +-----------------+     +-------------------+
|  User clicks |     |  Auth callback   |     |  Record in       |     |  /auth/callback   |
|  magic link  |---->|  verifies token  |---->|  magic_link_     |---->|  exchanges code   |
|              |     |  (Supabase)      |     |  tokens table    |     |  for session      |
+--------------+     +------------------+     +-----------------+     +-------------------+
                                                                              |
                                                                              v
+--------------+     +------------------+     +-----------------+     +-------------------+
|  Redirected  |     |  Check: does     |     |  No workspace?   |     |  POST /api/v1/    |
|  to /projects|<----|  user belong to  |     |  -> /onboarding  |---->|  workspaces RPC:  |
|  (normal)    |     |  any workspace?  |     |                  |     |  bunkai_bootstrap_|
+--------------+     +------------------+     +-----------------+     |  workspace(slug,  |
                                                                      |  name)            |
                                                                      +-------------------+
                                                                              |
                                                                              v
                                                                      +-------------------+
                                                                      |  Atomic: INSERT   |
                                                                      |  workspaces +     |
                                                                      |  workspace_members|
                                                                      |  (role=owner)     |
                                                                      |  -> /projects     |
                                                                      +-------------------+
```

**Narrative**:
1. User lands on `/(auth)/login`, enters their email address.
2. Client POSTs to `POST /api/v1/auth/magic-link` with `{ email }`.
3. Endpoint calls Supabase Auth `signInWithOtp`. A record is written to `magic_link_tokens` + `magic_link_token_secrets` (service_role) for replay detection.
4. Supabase GoTrue sends a magic link via email (Resend in production, SMTP in dev).
5. User clicks the link, which hits `/auth/callback`. Supabase verifies the token and exchanges it for a session.
6. On session established, the app checks: does this user belong to any workspace?
7. If NO workspaces → redirect to `/(app)/onboarding`. User provides a slug (lowercase, digits, hyphens, 3–40 chars) and a name.
8. Onboarding POSTs to `POST /api/v1/workspaces`, which calls the `bunkai_bootstrap_workspace` SECURITY DEFINER RPC.
9. The RPC atomically INSERTs into `workspaces` and `workspace_members` (owner + active) in one transaction. Returns the workspace UUID.
10. User is redirected to `/(app)/projects`.

**Business Rules**:
- Slug must match `/^[a-z0-9][a-z0-9-]{1,38}[a-z0-9]$/`. Collision raises 23505 (no silent coalesce — the slug is part of the URL).
- Workspace creator is automatically assigned `role = 'owner'`, `status = 'active'`.
- Plan defaults to `'community'`. Cloud/enterprise plans are future features.
- A user cannot belong to zero workspaces after onboarding completes — the `bunkai_bootstrap_workspace` RPC is the only path to create the first one.

**Source Files**:
- `app/(auth)/login/page.tsx` — login page
- `app/api/v1/auth/magic-link/route.ts` — magic-link endpoint
- `app/auth/callback/route.ts` — auth callback handler
- `app/api/v1/workspaces/route.ts` — workspace creation (calls RPC)
- `app/(app)/onboarding/page.tsx` — onboarding wizard
- `supabase/migrations/0006_bootstrap_workspace.sql` — `bunkai_bootstrap_workspace`
- `supabase/migrations/0009_cross_cutting.sql` — `magic_link_tokens` table

---

### 3.2 Flow B2 — Team Invitation

```
+--------------+     +------------------+     +-----------------+     +-------------------+
|  Admin visits |    |  POST /api/v1/    |     |  Generate token, |    |  Token returned   |
|  /members    |--->|  workspaces/       |---->|  SHA-256 hash,   |---->|  once. Invite URL |
|  invites user |    |  [id]/invites     |     |  store in secrets|     |  = /invites/accept|
|  by email     |    |  {email,role}     |     |  table. Insert    |     |  ?token=<raw>    |
+--------------+     +------------------+     |  invite row.     |     +-------------------+
                                              +-----------------+
                                                                              |
                                                                              v
+--------------+     +------------------+     +-----------------+     +-------------------+
|  Invitee     |     |  POST /api/v1/    |     |  Lookup by hash  |    |  INSERT into      |
|  visits URL  |---->|  invites/accept   |---->|  in secrets table|---->|  workspace_members|
|  enters      |     |  { token }        |     |  Verify: exists,  |    |  (role from invite|
|  accept page |     |                   |     |  not expired,     |    |  status=active)   |
+--------------+     +------------------+     |  not revoked,     |    +-------------------+
                                              |  not accepted     |
                                              +-----------------+
```

**Narrative**:
1. Workspace admin or owner visits `/(app)/workspaces/[id]/members` and initiates an invitation by providing email + role.
2. Client POSTs to `POST /api/v1/workspaces/[id]/invites` with `{ email, role }`.
3. Server generates a random token, computes SHA-256, stores the hash in `workspace_invite_secrets` (service_role), and inserts the invite row in `workspace_invites` with a 7-day expiry.
4. Raw token is returned once in the response. The inviter shares the invite URL containing the raw token.
5. Invitee visits `/invites/accept?token=<raw>` and submits the acceptance form.
6. Client POSTs to `POST /api/v1/invites/accept` with `{ token }`.
7. Server hashes the raw token, matches against `workspace_invite_secrets`, validates: exists, not expired, not revoked, not already accepted.
8. On success: INSERT into `workspace_members` with the role from the invite, `status = 'active'`. The invite row is updated with `accepted_at` + `accepted_by_user_id`.
9. Invitee is now an active member of the workspace.

**Business Rules**:
- Only admins/owners can issue invites (RLS policy `workspace_invites_insert_admin`).
- Invite tokens expire after 7 days (column default).
- Invite can be revoked (UPDATE `revoked_at`) by admin/owner before acceptance.
- Only admins/owners can see invite list (RLS `workspace_invites_select_admin`).
- The invited email does NOT need to match the authenticated user's email at acceptance time — the token is the bearer proof.
- An invite cannot be accepted twice (accepted_at check).
- No DELETE policy for invites — they remain as audit trail.

**Source Files**:
- `app/api/v1/workspaces/[id]/invites/route.ts` — create/list invites
- `app/api/v1/workspaces/[id]/invites/[inviteId]/route.ts` — single invite CRUD
- `app/api/v1/invites/accept/route.ts` — accept endpoint
- `app/invites/accept/page.tsx` — invite acceptance page
- `app/(app)/workspaces/[id]/members/page.tsx` — member management
- `lib/api/invite-tokens.ts` — token generation + hashing
- `supabase/migrations/0010_workspace_invites.sql` — schema
- `supabase/migrations/0011_split_token_secrets.sql` — secret isolation

---

### 3.3 Flow B3 — ATC Authoring

```
+--------------+     +------------------+     +-----------------+     +-------------------+
|  User opens  |     |  Navigate module |     |  Open ATC editor |    |  Monaco editor    |
|  project     |---->|  tree (left pane)|---->|  (right pane)    |---->|  (title, layer,   |
|  (slug URL)  |     |  select story    |     |  select/create   |     |  tags, steps,     |
+--------------+     +------------------+     |  ATC             |     |  assertions, ACs) |
                                              +-----------------+     +-------------------+
                                                                              |
                                                                              v
+--------------+     +------------------+     +-----------------+     +-------------------+
|  Save: POST  |     |  RPC: bunkai_    |     |  Within single   |    |  Error? Rollback  |
|  /api/v1/atcs |---->|  save_atc()     |---->|  plpgsql txn:    |---->|  entire save.     |
|  RPC call    |     |  (SEC INVOKER)   |     |  1. UPDATE atcs  |     |  Success? Return  |
+--------------+     +------------------+     |  2. DELETE+INSERT|     |  void (200).      |
                                              |     steps        |     +-------------------+
                                              |  3. DELETE+INSERT|
                                              |     assertions   |
                                              |  4. DELETE+INSERT|
                                              |     AC links     |
                                              +-----------------+
```

**Narrative**:
1. User navigates to `/(app)/projects/[projectSlug]`.
2. Module tree loads from `modules` table (recursive CTE, ordered by `path` + `position`).
3. User selects a module or user story in the tree, then selects or creates an ATC in the right pane.
4. ATC editor loads: title, layer (UI/API/Unit dropdown), tags, user_story selector.
5. Steps section: ordered list of `content` + optional `input_data` + `expected`. Add/remove/reorder.
6. Assertions section: ordered list of `content` statements. Add/remove/reorder.
7. AC anchor section: multi-select from the story's acceptance criteria list (M:N binding).
8. User clicks Save. Client calls `POST /api/v1/atcs` which invokes `bunkai_save_atc` RPC.
9. The RPC (SECURITY INVOKER — RLS evaluated as caller) runs in one transaction:
   - UPDATEs the ATC header (title, layer, tags, user_story_id, bumps version)
   - DELETEs all existing steps, re-INSERTs from JSON array (position-driven)
   - DELETEs all existing assertions, re-INSERTs from JSON array
   - DELETEs all existing AC links, re-INSERTs from UUID array
10. Any RLS violation or constraint failure rolls back the entire transaction.

**Business Rules**:
- ATC `slug` is unique per project (auto-generated from title).
- `layer` must be one of `'UI'`, `'API'`, `'Unit'` (CHECK constraint).
- `version` auto-increments on every save — future optimistic-lock handle.
- `user_story_id` FK has ON DELETE RESTRICT — cannot delete a story with linked ATCs.
- Full-text search `tsv` column is refreshed by trigger on INSERT/UPDATE of `title` or `tags`.
- `updated_at` is auto-set by trigger on every UPDATE.
- An ATC can be linked to N acceptance criteria (M:N). At least one AC is enforced at the application layer in MVP.
- Step `input_data` and `expected` are nullable text fields (optional for manual tests, required for auto-run).
- The child-row replace strategy deletes all children and re-inserts — no diff/preserve of child row IDs.

**Source Files**:
- `app/(app)/projects/[projectSlug]/page.tsx` — project dashboard (module tree)
- `app/(app)/projects/[projectSlug]/atcs/[atcId]/page.tsx` — ATC editor
- `lib/atc-parse.ts` — ATC parsing utilities
- `lib/supabase/rpc.ts` — RPC helper
- `supabase/migrations/0007_save_atc.sql` — `bunkai_save_atc` RPC
- `supabase/migrations/0004_atcs.sql` — `atcs`, `atc_steps`, `atc_assertions`, `atc_acceptance_criteria`
- `supabase/migrations/0003_authoring.sql` — `user_stories`, `acceptance_criteria`

---

### 3.4 Flow B4 — Personal Access Token (PAT) Lifecycle

```
+--------------+     +------------------+     +-----------------+     +-------------------+
|  User visits  |    |  POST /api/v1/    |     |  Generate        |    |  Response returns |
|  settings/    |--->|  tokens { name,   |---->|  bk_pat_<prefix> |---->|  bk_pat_<prefix>. |
|  API tokens   |    |  scopes,          |     |  .<secret>       |    |  <secret> exactly |
|               |    |  workspace_id?,   |     |  SHA-256 secret, |    |  ONCE.            |
+--------------+     |  expires_at? }    |     |  store in        |    +-------------------+
                     +------------------+     |  access_token_   |
                                              |  secrets         |
                                              +-----------------+

+--------------+     +------------------+     +-----------------+
|  CI/CLI uses |     |  Bearer auth      |     |  Middleware:      |
|  PAT as      |---->|  header:          |---->|  1. Extract prefix|
|  bearer token|     |  Authorization:   |     |  2. O(1) lookup   |
|              |     |  Bearer bk_pat_*  |     |  3. SHA-256 verify|
+--------------+     +------------------+     |  4. Check expiry   |
                                              |  5. Check revocation|
                                              |  6. Set user context|
                                              +--------------------+

+--------------+     +------------------+
|  User revokes|     |  PATCH /api/v1/   |
|  token       |---->|  tokens/[id]      |
|  (soft)      |     |  { revoked: true }|
+--------------+     +------------------+
```

**Narrative**:
1. User visits settings/API tokens page and submits a token creation form with `name`, `scopes` (multi-select from `atc:read`, `atc:write`, `run:execute`, `workspace:admin`), optional `workspace_id` (null = global), and optional `expires_at`.
2. Client POSTs to `POST /api/v1/tokens`. RLS policy `access_tokens_insert_own` ensures only the authenticated user can create their own tokens.
3. Server generates a random secret, computes SHA-256, inserts the hash into `access_token_secrets` (service_role), and inserts the token metadata (prefix = first 12 chars of raw secret) into `access_tokens`.
4. Response returns the raw `bk_pat_<prefix>.<secret>` token exactly once. The prefix enables O(1) lookup in the bearer middleware; the full secret is never stored.
5. CI/CLI attaches `Authorization: Bearer bk_pat_<prefix>.<secret>` to API requests.
6. Bearer middleware (`lib/api/middleware/bearer.ts`):
   - Splits prefix + secret from the token
   - Searches `access_tokens` by `token_prefix` (indexed, O(1))
   - Loads the matching hash from `access_token_secrets` (service_role)
   - Computes SHA-256 of the provided secret, constant-time compare
   - Checks `revoked_at IS NULL` and `expires_at > now()`
   - Sets authenticated user context with scopes
7. To revoke: user PATCHes `PATCH /api/v1/tokens/[id]` with `{ revoked: true }`. This is a soft delete — the row stays for audit.
8. No DELETE policy exists for access_tokens. Revocation is always soft.

**Business Rules**:
- Scopes must be a subset of `['atc:read', 'atc:write', 'run:execute', 'workspace:admin']` (CHECK constraint).
- At least one scope is required (non-empty array CHECK).
- `token_prefix` is the first 12 chars of the raw secret — indexed for fast lookup.
- `hash` column was moved to `access_token_secrets` in Migrations 0011-0012 for secret isolation.
- Token can have `workspace_id = NULL` (global — cross-workspace for AI agents) or a specific workspace.
- RLS restricts access_tokens to owner-only (SELECT/INSERT/UPDATE by `auth.uid() = user_id`).
- Revoked tokens remain as audit trail — no hard delete.

**Source Files**:
- `app/api/v1/tokens/route.ts` — create/list tokens
- `app/api/v1/tokens/[id]/route.ts` — single token CRUD + revoke
- `lib/api/pat.ts` — PAT generation + verification
- `lib/api/middleware/bearer.ts` — bearer auth middleware
- `supabase/migrations/0008_access_tokens.sql` — schema
- `supabase/migrations/0011_split_token_secrets.sql` — secret table
- `supabase/migrations/0012_drop_legacy_token_hashes.sql` — cleanup

---

### 3.5 Flow B5 — Headless Authentication (Signin/Signup for CI/CLI)

```
+--------------+     +------------------+     +-----------------+     +-------------------+
|  CI/CLI posts|     |  Validate         |     |  GoTrue          |    |  On success,      |
|  credentials |---->|  email + password |---->|  session OR      |---->|  mint PAT with    |
|  to signin/  |     |  in request body  |     |  on signup:      |     |  requested scopes |
|  signup      |     |                   |     |  create user     |     |  Return bk_pat_*  |
+--------------+     +------------------+     +-----------------+     +-------------------+

+--------------+     +------------------+     +-----------------+
|  Client uses |     |  Response body:   |     |  Response includes|
|  bk_pat_* as |<----|  - token          |<----|  workspace_id    |
|  bearer for  |     |  - user info      |     |  (if applicable)  |
|  subsequent  |     |  - scopes         |     |  expires_at       |
|  API calls   |     |  - expires_at     |     |                   |
+--------------+     +------------------+     +-----------------+
```

**Narrative**:
1. CI pipeline or CLI tool posts credentials to `POST /api/v1/auth/signin` (existing user) or `POST /api/v1/auth/signup` (new user) with `{ email, password, name?, scopes? }`.
2. Signin: Server calls Supabase Auth `signInWithPassword`. Returns session.
3. Signup: Server calls Supabase Auth `signUp` (creates user in `auth.users`). On success, returns session.
4. In both cases, after successful auth, the server mints a PAT via the same logic as Flow B4, scoped to the requested scopes (or default `atc:read`).
5. The PAT raw secret is returned in the response body exactly once.
6. The client stores the PAT and uses it as a Bearer token for all subsequent API calls.
7. The signin response also includes user info: id, email, workspaces list, active workspace.

**Business Rules**:
- Password-based auth is a secondary modality — magic link is the primary interactive flow.
- PAT minted on signin/signup has the scopes requested in the body (or defaults).
- The PAT can have an optional `expires_at` to auto-expire CI tokens.
- The server never returns the PAT raw secret again — the client must store it.
- Signup creates the auth user but does NOT create a workspace (separate from onboarding).
- Unlike the web flow, headless auth does not redirect — it returns JSON with the PAT.

**Source Files**:
- `app/api/v1/auth/signin/route.ts` — signin endpoint
- `app/api/v1/auth/signup/route.ts` — signup endpoint
- `lib/api/auth.ts` — auth resolution (dual-mode: session + PAT)
- `lib/api/pat.ts` — PAT minting
- `lib/api/middleware/bearer.ts` — bearer verification

---

### 3.6 Flow B6 — User Introspection (GET /api/v1/me)

```
+--------------+     +------------------+     +-----------------+     +-------------------+
|  Client GETs |     |  Auth resolution  |    |  Session mode:   |    |  PAT mode:        |
|  /api/v1/me  |---->|  (dual-mode)      |---->|  Read auth.uid() |    |  Read token       |
|              |     |  1. Check session |     |  from Supabase   |    |  metadata from    |
|              |     |  2. Fallback:     |     |  session cookie  |    |  bearer middleware|
+--------------+     |     PAT bearer    |     +-----------------+    +-------------------+
                     +------------------+               |                        |
                                                        +------------------------+
                                                                       |
                                                                       v
                                                               +-------------------+
                                                               |  Response:        |
                                                               |  - user id, email |
                                                               |  - workspaces[]   |
                                                               |  - active_ws      |
                                                               |  - auth.source    |
                                                               |  - auth.scopes    |
                                                               |  - bk_active_ws   |
                                                               |    cookie value   |
                                                               +-------------------+
```

**Narrative**:
1. Client sends `GET /api/v1/me`. Auth resolved by the dual-mode handler in `lib/api/auth.ts`.
2. Dual-mode resolution:
   - First: check for a valid Supabase session cookie. If found, `auth.uid()` is the authenticated user.
   - Second: check for `Authorization: Bearer bk_pat_*` header. If found, resolve user from PAT via bearer middleware.
   - If neither, respond 401.
3. Query `auth.users` for the resolved user_id to get email + metadata.
4. Query `workspace_members` + `workspaces` for all workspaces the user belongs to (with roles).
5. Check `bk_active_ws` cookie (90-day httpOnly) for the last active workspace.
6. If a PAT authenticates and the token has a `workspace_id`, that becomes the active workspace context.
7. Response returns the principal with full workspace context, auth source (`session` or `pat`), and granted scopes.

**Business Rules**:
- Session-based auth takes precedence over PAT bearer auth.
- Response MUST include `auth.source` so clients can adapt behavior (e.g., PAT lacks refresh capability).
- `bk_active_ws` cookie is set via the active-workspace endpoint (Flow B7), 90-day expiry, httpOnly.
- Workspaces list includes `role` and `status` for each membership.
- Global PATs (workspace_id = NULL) return all workspaces. Scoped PATs return only the token's workspace.
- Response is read-only — no mutation happens on `/me`.

**Source Files**:
- `app/api/v1/me/route.ts` — introspection endpoint
- `lib/api/auth.ts` — dual-mode auth resolution
- `lib/api/middleware/bearer.ts` — PAT bearer verification
- `lib/api/workspace-cookie.ts` — `bk_active_ws` cookie utilities
- `lib/supabase/server.ts` — server-side Supabase client

---

### 3.7 Flow B7 — Active Workspace Switching

```
+--------------+     +------------------+     +-----------------+     +-------------------+
|  User selects |    |  POST /api/v1/    |     |  Validate:       |    |  Set bk_active_ws |
|  workspace    |--->|  me/active-       |---->|  Is user active  |---->|  cookie:          |
|  from dropdown|    |  workspace        |     |  member of target|     |  - httpOnly       |
|               |    |  { workspace_id } |     |  workspace?      |     |  - SameSite=Lax   |
+--------------+     +------------------+     +-----------------+     |  - Path=/         |
                                                                      |  - 90-day maxAge  |
                                                                      +-------------------+
                                                                              |
                                                                              v
                                                                      +-------------------+
                                                                      |  Subsequent       |
                                                                      |  requests scoped  |
                                                                      |  to active        |
                                                                      |  workspace        |
                                                                      |  context          |
                                                                      +-------------------+
```

**Narrative**:
1. User selects a workspace from the workspace switcher dropdown (top navbar).
2. Client POSTs to `POST /api/v1/me/active-workspace` with `{ workspace_id }`.
3. Server validates the user has an active (`status = 'active'`) membership in the target workspace.
4. On validation success, server sets the `bk_active_ws` cookie:
   - `httpOnly: true` (not accessible from JavaScript)
   - `sameSite: 'lax'` (sent on top-level navigations, not on cross-origin subrequests)
   - `path: '/'` (available to all routes)
   - `maxAge: 90 days`
5. Cookie value is the workspace UUID.
6. Subsequent requests read `bk_active_ws` from cookies to determine the active workspace scope.
7. The middleware in `lib/supabase/with-workspace.ts` loads the workspace context for server components and API routes.
8. Client updates UI to reflect the new active workspace (project list, member list, etc.).

**Business Rules**:
- User can only switch to a workspace where they have `status = 'active'`.
- Cookie is httpOnly — JavaScript cannot tamper with it.
- 90-day expiry means casual users don't need to re-select every session.
- The middleware resolves `bk_active_ws` separately from the JWT session — it's an application-level cookie, not an auth cookie.
- If the cookie is missing or the user is no longer a member, requests fall back to the first workspace in the user's membership list.

**Source Files**:
- `app/api/v1/me/active-workspace/route.ts` — workspace switch endpoint
- `lib/api/workspace-cookie.ts` — cookie get/set/clear utilities
- `lib/supabase/with-workspace.ts` — server-side workspace context loader
- `middleware.ts` — Next.js middleware (active workspace injection)

---

## 4. State Machines

### 4.1 SM1 — ATC Status

```
                    +-----------+
                    |   unrun   |<---------------------------+
                    +-----------+                            |
                          |                                  |
         +----------------+----------------+                 |
         |                |                |                 |
         v                v                v                 |
  +-----------+    +-----------+    +-----------+           |
  |  running  |    |  skipped  |    | (direct    |           |
  +-----------+    +-----------+    |  set from  |           |
         |              |           |  editor)   |           |
  +------+------+       |           +-----------+           |
  |      |      |       |                                  |
  v      v      v       |                                  |
+----+ +----+ +------+  |                                  |
|pass| |fail| |blocked|  |                                  |
+----+ +----+ +------+  |                                  |
  |      |      |       |                                  |
  +------+------+       |                                  |
         |              |                                  |
         v              v                                  |
  (re-execute: set to running)                             |
         |              |                                  |
         +--------------+----------------------------------+
```

**Transitions Table**:

| From | To | Trigger | Effects |
|---|---|---|---|
| unrun | running | User executes ATC | Status set to 'running', execution begins |
| unrun | skipped | User marks as skipped | Status set to 'skipped', no execution |
| running | pass | All assertions pass | Status set to 'pass', updated_at refreshed |
| running | fail | Any assertion fails | Status set to 'fail', updated_at refreshed |
| running | blocked | Execution blocked (e.g., dependency) | Status set to 'blocked', reason logged |
| pass | running | User re-executes | Status set to 'running', version not bumped (execution, not edit) |
| fail | running | User re-executes | Status set to 'running' |
| blocked | running | User re-executes | Status set to 'running' |
| skipped | running | User re-executes | Status set to 'running', un-skip |

**Business Rules**:
- Status is a CHECK-constrained enum on `atcs.status`: `'pass', 'fail', 'blocked', 'skipped', 'running', 'unrun'`.
- Default status on INSERT is `'unrun'`.
- Status transitions do NOT bump version (version bumps only on content save via `bunkai_save_atc`).
- Execution is a future feature (MVP: status is set manually by the user).
- No transition exists from any terminal state to `'skipped'` except from `'unrun'`.
- `'running'` can transition to `'pass'`, `'fail'`, or `'blocked'`.

**Source Files**:
- `supabase/migrations/0004_atcs.sql` — status CHECK constraint
- `lib/atc-parse.ts` — ATC execution logic (future)

---

### 4.2 SM2 — Workspace Member Status

```
                    +-----------+
                    |  invited  |
                    +-----------+
                          |
              +-----------+-----------+
              |                       |
              v                       v
        +-----------+          +-----------+
        |  active   |          |  expired  |  (invitation link expired)
        +-----------+          +-----------+
              |
              v
        +-----------+
        | suspended |------>| active |  (admin reinstates)
        +-----------+
                          |
                          v
                    +-----------+
                    |  revoked  |  (admin cancels, no return)
                    +-----------+
```

**Transitions Table**:

| From | To | Trigger | Effects |
|---|---|---|---|
| invited | active | Invitee accepts invitation | `joined_at` set to now(), `status = 'active'` |
| invited | expired | 7 days pass without acceptance | `status` stays `'invited'`, row expires logically (checked in RLS + app queries) |
| invited | revoked | Admin revokes the invite | `revoked_at` set on invite row; member row may not exist yet |
| active | suspended | Admin suspends member | `status = 'suspended'`, RLS helper returns false, member locked out |
| suspended | active | Admin reinstates member | `status = 'active'`, access restored |
| active | revoked | Admin cancels invite (post-acceptance) | `revoked_at` set on invite row; member row updated |

**Business Rules**:
- Only `active` members can see workspace data (RLS helpers check `status = 'active'`).
- `invited` status exists on the `workspace_members` row (or may be pre-created at invite time). Row is invisible to non-active RLS checks.
- `suspended` members retain their role but have no access until reinstated.
- An invite acceptance also transitions the invite row's `accepted_at`.
- An admin can revoke an invite before OR after acceptance (different mechanisms: before = UPDATE `workspace_invites.revoked_at`, after = also UPDATE `workspace_members` row).

**Source Files**:
- `supabase/migrations/0001_tenancy.sql` — `workspace_members` status CHECK
- `supabase/migrations/0005_rls_helpers.sql` — `bunkai_is_workspace_member` (status check)
- `supabase/migrations/0010_workspace_invites.sql` — invite schema

---

### 4.3 SM3 — Personal Access Token Lifecycle

```
                    +-----------+
                    |  active   |
                    +-----------+
                     |        |
                     v        v
               +--------+  +-----------+
               | revoked|  |  expired  |
               +--------+  +-----------+
```

**Transitions Table**:

| From | To | Trigger | Effects |
|---|---|---|---|
| active | revoked | User revokes token via PATCH | `revoked_at = now()`, token no longer authenticates |
| active | expired | `expires_at` passes | Token no longer authenticates. Row not modified — expiry is checked at verification time. |

**Business Rules**:
- Token is `active` when `revoked_at IS NULL AND (expires_at IS NULL OR expires_at > now())`.
- Revocation is soft (UPDATE `revoked_at`, never DELETE).
- Expiry is evaluated at verification time — no cron job flips status.
- A token can be both revoked and expired (revoked_at wins in evaluation order).
- The raw secret is shown only once — the user cannot recover a lost secret; they must create a new token.
- `last_used_at` is updated on every successful authentication (for audit + idle detection).

**Source Files**:
- `app/api/v1/tokens/[id]/route.ts` — revoke endpoint
- `lib/api/pat.ts` — verification (checks revoked_at + expires_at)
- `lib/api/middleware/bearer.ts` — bearer auth middleware
- `supabase/migrations/0008_access_tokens.sql` — schema

---

## 5. Automatic Processes

### 5.1 Database Triggers

| Trigger | Table | Event | Function | Why It Exists |
|---|---|---|---|---|
| `atcs_set_updated_at` | `atcs` | BEFORE UPDATE | `bunkai_set_updated_at()` | Keeps `updated_at` current on every ATC modification. Used for sorting, cache invalidation, and audit. |
| `atcs_refresh_tsv` | `atcs` | BEFORE INSERT OR UPDATE OF title, tags | `bunkai_atcs_refresh_tsv()` | Rebuilds the `tsv` (tsvector) column from `title` + flattened `tags`. Backs the full-text search GIN index for the ATC search UI. |

**Trigger Function Details**:

```
bunkai_set_updated_at()
  Language: plpgsql
  Volatility: STABLE (but called in BEFORE trigger)
  search_path: '' (Supabase linter compliant)
  Logic: new.updated_at := now(); return new;

bunkai_atcs_refresh_tsv()
  Language: plpgsql
  search_path: ''
  Logic: new.tsv := to_tsvector('english', coalesce(new.title,'') || ' ' || coalesce(array_to_string(new.tags, ' '), ''));
```

**Source Files**:
- `supabase/migrations/0004_atcs.sql` — both trigger functions + trigger creation

### 5.2 RPC Functions (Postgres Stored Procedures)

| Function | Language | Security | Purpose | Why It Exists |
|---|---|---|---|---|
| `bunkai_bootstrap_workspace(slug, name)` | plpgsql | SECURITY DEFINER | Atomic workspace + owner membership creation | Solves the multi-tenant chicken-and-egg: INSERT into `workspaces` (which allows self-insert as owner) + INSERT into `workspace_members` (which requires admin/owner — can't satisfy before the workspace exists). Single RPC bypasses RLS, returns workspace UUID. |
| `bunkai_save_atc(atc_id, title, layer, tags, user_story_id, steps[], assertions[], ac_ids[])` | plpgsql | SECURITY INVOKER | Atomic ATC save with child-row replace | Replaces 4 separate PostgREST round trips (UPDATE atcs + DELETE/INSERT on 3 child tables) with a single transactional RPC. RLS is still evaluated as the caller. |
| `bunkai_is_workspace_member(ws_id)` | sql | SECURITY DEFINER | RLS helper: is caller active member? | Encapsulates the membership EXISTS check. SECURITY DEFINER avoids infinite recursion in `workspace_members.SELECT` policy (Migration 0005 fix for 42P17). |
| `bunkai_can_write_workspace(ws_id)` | sql | SECURITY DEFINER | RLS helper: can caller write? | Same as above but checks `role IN ('member','admin','owner')`. Used by INSERT/UPDATE/DELETE policies. |
| `bunkai_is_workspace_admin(ws_id)` | sql | SECURITY DEFINER | RLS helper: is caller admin/owner? | Admin+owner check. Used by `workspace_members` and `workspace_invites` mutation policies. |
| `bunkai_is_workspace_owner(ws_id)` | sql | SECURITY DEFINER | RLS helper: is caller owner? | Owner-only check. Used by `workspaces` UPDATE/DELETE policies. |

**Helper Function Permission Shape**:
- EXECUTE revoked from `public` and `anon` — anonymous callers cannot hit `/rest/rpc/bunkai_*`.
- EXECUTE granted to `authenticated` — required because RLS evaluates these as the calling role, not as table owner.
- Lint warning 0029 (`authenticated_security_definer_function_executable`) is accepted: helpers return booleans, never row data, and the `/rpc` surface is read-only membership probing.

**Source Files**:
- `supabase/migrations/0005_rls_helpers.sql` — all 4 helper functions + policy refactor
- `supabase/migrations/0006_bootstrap_workspace.sql` — `bunkai_bootstrap_workspace`
- `supabase/migrations/0007_save_atc.sql` — `bunkai_save_atc`

### 5.3 RLS Policy Summary

Every table in `public` schema has Row-Level Security enabled. The pattern is consistent:

| Table | SELECT | INSERT | UPDATE | DELETE | Who resolves workspace? |
|---|---|---|---|---|---|
| `workspaces` | `bunkai_is_workspace_member` | Self-owner (auth.uid() = owner_user_id) | `bunkai_is_workspace_owner` | `bunkai_is_workspace_owner` | Direct (id) |
| `workspace_members` | Self OR `bunkai_is_workspace_admin` | `bunkai_is_workspace_admin` | `bunkai_is_workspace_admin` | `bunkai_is_workspace_admin` | Direct (workspace_id) |
| `projects` | `bunkai_is_workspace_member` | `bunkai_can_write_workspace` | `bunkai_can_write_workspace` | `bunkai_can_write_workspace` | `projects.workspace_id` |
| `modules` | Via `projects` → `bunkai_is_workspace_member` | Via `projects` → `bunkai_can_write_workspace` | Via `projects` → `bunkai_can_write_workspace` | Via `projects` → `bunkai_can_write_workspace` | Via `modules.project_id` → `projects.workspace_id` |
| `user_stories` | Via modules → projects → `bunkai_is_workspace_member` | Via modules → projects → `bunkai_can_write_workspace` | Same | Same | Via `user_stories.module_id` → `modules.project_id` → `projects.workspace_id` |
| `acceptance_criteria` | Via user_stories → modules → projects | Same chain | Same | Same | Via `acceptance_criteria.user_story_id` → chain |
| `atcs` | Via `projects` → `bunkai_is_workspace_member` | Via `projects` → `bunkai_can_write_workspace` | Same | Same | Via `atcs.project_id` → `projects.workspace_id` |
| `atc_steps` | Via atcs → projects → `bunkai_is_workspace_member` | Via atcs → projects → `bunkai_can_write_workspace` | Same | Same | Via `atc_steps.atc_id` → chain |
| `atc_assertions` | Same as atc_steps | Same | Same | Same | Same chain |
| `atc_acceptance_criteria` | Same as atc_steps | Same | Same | Same | Same chain |
| `access_tokens` | `auth.uid() = user_id` | `auth.uid() = user_id` | `auth.uid() = user_id` | No DELETE policy | Direct (owner-only) |
| `access_token_secrets` | No client policies | No client policies | No client policies | No client policies | service_role only |
| `workspace_invites` | `bunkai_is_workspace_admin` | `bunkai_is_workspace_admin` | `bunkai_is_workspace_admin` | `bunkai_is_workspace_admin` | Direct (workspace_id) |
| `workspace_invite_secrets` | No client policies | No client policies | No client policies | No client policies | service_role only |
| `magic_link_tokens` | No client policies | No client policies | No client policies | No client policies | service_role only |
| `magic_link_token_secrets` | No client policies | No client policies | No client policies | No client policies | service_role only |
| `idempotency_keys` | `user_id = auth.uid()` | `user_id = auth.uid()` | `user_id = auth.uid()` | No DELETE policy | Direct (owner-only) |
| `activity_log` | `bunkai_is_workspace_member` (non-null workspace) | No client policies | No client policies | No client policies | Direct (workspace_id), writes via service_role only |
| `feature_flags` | Global: any authenticated. Workspace: `bunkai_is_workspace_member` | No client policies | No client policies | No client policies | Writes via service_role only |
| `user_view_state` | `user_id = auth.uid()` | `user_id = auth.uid()` | `user_id = auth.uid()` | `user_id = auth.uid()` | Direct (owner-only) |

**Key design decisions**:
- Secret tables (`*_secrets`, `magic_link_tokens`) have ALL permissions revoked from `anon`, `authenticated`, `qa_inspector_ro`, `qa_inspector_rw` — only `service_role` can access them.
- `activity_log` writes happen exclusively through `service_role` in the logging middleware — not through client mutations.
- No DELETE policy on `access_tokens`, `idempotency_keys` — rows persist for audit.
- The helper function approach (Migration 0005) replaced inlined EXISTS subqueries to fix 42P17 infinite recursion.

---

## 6. External Integrations

### 6.1 Supabase

```
+==========================================================================================+
|                              SUPABASE INTEGRATION                                        |
|                                                                                         |
|  +-------------------+     +-------------------+     +-------------------+              |
|  |    SUPABASE AUTH   |     |  POSTGRESQL (RDS) |     |   SUPABASE STORAGE |              |
|  |    (GoTrue)        |     |  (20 tables)      |     |   (S3-compatible)  |              |
|  |                    |     |                    |     |                    |              |
|  | - Magic-link OTP   |     | - All public.*     |     | - File attachments |              |
|  | - Password auth    |     | - RLS on all tables|     |   for ATCs         |              |
|  | - JWT session mgmt |     | - 6 RPC functions  |     |   (future feature) |              |
|  | - User CRUD        |     | - 2 triggers       |     |                    |              |
|  | - auth.users       |     | - GIN indexes      |     |                    |              |
|  +-------------------+     +-------------------+     +-------------------+              |
|           |                         |                         |                         |
|           v                         v                         v                         |
|  +------------------------------------------------------------------+                  |
|  |                    BUNKAI NEXT.JS APP                            |                  |
|  +------------------------------------------------------------------+                  |
+==========================================================================================+
```

**What it does**: Supabase provides the entire backend infrastructure: authentication (GoTrue), PostgreSQL database (with RLS), and object storage.

**Data impact**: All 20 tables live in the `public` schema of the Supabase PostgreSQL instance. `auth.users` is the user identity source (managed by GoTrue). RLS policies on every table enforce multi-tenant isolation at the database level — the Next.js app never needs to filter by `workspace_id` in application code.

**Dependent flows**: B1 (Onboarding), B2 (Invitation), B5 (Headless Auth), B6 (Introspection), B7 (Workspace Switching). Every single API route depends on the Supabase client for auth and data access.

**Source Files**:
- `lib/supabase/server.ts` — server-side client (with service_role for admin ops)
- `lib/supabase/client.ts` — browser-side client (anon key)
- `lib/supabase/admin.ts` — admin client (service_role)
- `lib/supabase/rpc.ts` — RPC invocation helper
- `lib/supabase/with-workspace.ts` — workspace context loader

---

### 6.2 Vercel

```
+==========================================================================================+
|                              VERCEL INTEGRATION                                          |
|                                                                                         |
|  +-------------------+     +-------------------+     +-------------------+              |
|  |   VERCEL HOSTING   |     |  AUTO-DEPLOY      |     |  ENVIRONMENT       |              |
|  |                    |     |                    |     |  VARIABLES         |              |
|  | - Next.js 15       |     | - staging branch   |     |                    |              |
|  |   App Router       |     |   → staging env    |     | - NEXT_PUBLIC_*:    |              |
|  | - Edge middleware  |     | - main branch      |     |   public vars      |              |
|  | - SSR + ISR        |     |   → production env |     | - SUPABASE keys     |              |
|  | - API routes       |     |                    |     | - RESEND key        |              |
|  |                    |     |                    |     | - Feature flags     |              |
|  +-------------------+     +-------------------+     +-------------------+              |
+==========================================================================================+
```

**What it does**: Vercel hosts the Next.js application with automatic deployments from the `staging` and `main` branches.

**Data impact**: Vercel holds environment variables that configure the Supabase client, Resend API key, and feature flags. No application data is stored on Vercel — all data lives in Supabase PostgreSQL.

**Dependent flows**: None directly — Vercel is the runtime platform, not a data dependency.

**Source Files**:
- `vercel.json` (if present)
- `.env.example` / `.env` — environment variable source of truth

---

### 6.3 Resend

```
+==========================================================================================+
|                              RESEND INTEGRATION                                          |
|                                                                                         |
|  +-------------------+                                                                  |
|  |   RESEND EMAIL     |                                                                 |
|  |                    |                                                                 |
|  | - Magic-link email |                                                                 |
|  | - Invitation email |                                                                 |
|  | - Status: CONFIGURED|                                                                 |
|  |   NOT sending in    |                                                                 |
|  |   MVP               |                                                                 |
|  +-------------------+                                                                  |
|           |                                                                              |
|           v                                                                              |
|  +-------------------+                                                                  |
|  |  BUNKAI APP        |                                                                 |
|  |  (auth endpoints)  |                                                                 |
|  +-------------------+                                                                  |
+==========================================================================================+
```

**What it does**: Resend handles transactional email delivery. In MVP, it is configured (API key present) but not actively sending emails — magic links and invites are surfaced via Supabase dashboard or direct link sharing.

**Data impact**: No Bunkai data is stored in Resend. Email sending is fire-and-forget.

**Dependent flows**: B1 (Onboarding — magic link delivery), B2 (Invitation — invite email).

**Source Files**:
- `app/api/v1/auth/magic-link/route.ts` — sends magic link (calls Resend in production)
- `app/api/v1/workspaces/[id]/invites/route.ts` — sends invite email (future)
- `lib/env.ts` — `RESEND_API_KEY` validation

---

### 6.4 Jira (External Issue Tracker)

```
+==========================================================================================+
|                              JIRA INTEGRATION (Passive)                                 |
|                                                                                         |
|  +-------------------+                                                                  |
|  |   JIRA CLOUD       |                                                                 |
|  |                    |                                                                 |
|  | - Tasks            |                                                                 |
|  | - Stories          |                                                                 |
|  | - Bugs             |                                                                 |
|  | - Epics            |                                                                 |
|  +-------------------+                                                                  |
|           |                                                                              |
|           |  external_id / external_url                                                  |
|           v                                                                              |
|  +-------------------+                                                                  |
|  |  BUNKAI user_stories|                                                                |
|  |  - external_id     |  (e.g., "UPEX-123")                                            |
|  |  - external_url    |  (e.g., "https://your-domain.atlassian.net/browse/UPEX-123")   |
|  +-------------------+                                                                  |
+==========================================================================================+
```

**What it does**: The `user_stories` table carries `external_id` (e.g., a Jira issue key) and `external_url` (a direct link to the issue) as reference fields. There is no active sync or webhook integration — this is a passive, manual link.

**Data impact**: Two nullable text columns on `user_stories`. No data flows between Jira and Bunkai automatically.

**Dependent flows**: B3 (ATC Authoring) — when authoring an ATC, the user can see which Jira story the test is linked to.

**Source Files**:
- `supabase/migrations/0003_authoring.sql` — `user_stories.external_id`, `user_stories.external_url`

---

## 7. Discovery Gaps

The following areas were identified during discovery as incomplete or absent in the codebase:

| # | Gap | Severity | Context |
|---|---|---|---|
| G1 | **ATC Execution Engine** — The `atcs.status` field has execution states (`running`, `pass`, `fail`, `blocked`) but no execution engine exists. Status is set manually by users in the MVP. | HIGH | Core value prop of Bunkai is "living, traceable acceptance tests that bridge business requirements and automated test execution." Without an execution engine, ATCs are static documentation. |
| G2 | **No Cron Jobs or Scheduled Tasks** — `idempotency_keys` has a 24h TTL, `workspace_invites` has 7-day expiry, and `magic_link_tokens` has 1h TTL, but no cleanup job exists to purge expired rows. | MEDIUM | Expired rows accumulate indefinitely. Supabase supports `pg_cron` but no cron extension is installed. |
| G3 | **No Webhook Support** — No webhook tables, endpoints, or delivery logic exists. External integrations (Jira sync, CI notification) would require webhooks. | MEDIUM | Jira is linked passively via `external_id`/`url`. CI integration requires manual PAT usage. No event-driven architecture. |
| G4 | **ATC Anchoring Moat is Application-Level** — The requirement that "an ATC must reference at least one AC" is enforced in the application layer, not via database constraint. `atc_acceptance_criteria` allows an ATC with zero AC links at the database level. | MEDIUM | Migration 0007 comment states "make structural by FK" as future work. A relational CHECK or trigger-based constraint would close this gap. |
| G5 | **Resend Email Not Active** — Resend is configured but email sending is disabled in MVP. Magic links and invitations must be shared manually. | MEDIUM | Affects flows B1 and B2. The user experience of onboarding and team invitations is incomplete without email delivery. |
| G6 | **Missing `atcs` Schema/API Endpoints** — No dedicated CRUD API routes for `atcs` were found. ATC authoring appears to rely on direct Supabase client calls or the `bunkai_save_atc` RPC. | LOW | The `bunkai_save_atc` RPC handles the write path, but a standard REST API for read/delete operations would improve testability and API completeness. |
| G7 | **No API Rate Limiting** — No rate-limiting middleware or database-backed rate limiter was found. PATs with `run:execute` scope could hammer the API. | LOW | Missing protection for abuse scenarios. A token-based or IP-based rate limiter (possibly using `idempotency_keys` as a building block) would address this. |
| G8 | **No Test Data Seeding** — Supabase seed file or migration-based seed data was not found. | LOW | Makes local development and QA onboarding harder — every developer starts with an empty database. |
| G9 | **Database `updated_at` Triggers Inconsistent** — `atcs` has `updated_at` auto-trigger. Other tables with `updated_at` columns (`feature_flags`, `user_view_state`) do not have auto-update triggers. | LOW | Inconsistent pattern. Could cause stale timestamp data on feature flag and view state updates. |
| G10 | **No GitHub Actions CI/CD** — No workflow YAML files were found in `.github/workflows/`. | MEDIUM | The project assessment confirms "NO CI/CD pipeline configured." Quality gates (lint, types, tests) must be run manually via `bun run repo:check`. |

---

*End of Business Data Map. Generated from source analysis of upex-bunkai-tms (12 Supabase migrations, 29 API route handlers, 21 library modules, 16 page components).*
