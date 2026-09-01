# User Personas — Bunkai TMS

> Generated: 2026-07-16
> Sources: `supabase/migrations/0001–0011`, `lib/types.ts`, `lib/api/auth.ts`, `workspace_members` CHECK constraint + RLS policies, `access_tokens` RLS, `workspace_invites` RLS
> Confidence: High — all claims backed by database-level RLS policy source code

---

## 1. Persona Discovery Summary

Bunkai TMS defines exactly four system roles enforced at the database level via the `workspace_members.role` CHECK constraint and PostgreSQL Row Level Security (RLS) policies. There is no application-level role mapping beyond these four — every authorization decision bottoms out in a `SECURITY DEFINER` helper function that queries `workspace_members`.role directly.

| # | Role | Source | Primary Access | Distinct Capability |
|---|------|--------|---------------|---------------------|
| 1 | **Viewer** | `workspace_members.role CHECK (role in ('viewer','member','admin','owner'))` — Source: migration 0001:44 | Read-only across all project-scoped tables | Zero mutation rights on any entity |
| 2 | **Member** | Same CHECK constraint | Full CRUD on projects, modules, stories, ACs, ATCs, steps, assertions | Standard read/write; cannot manage members or invites |
| 3 | **Admin** | Same CHECK constraint | Member rights + member management + invite issuance + activity log visibility | Can add/remove/suspend members; can issue and revoke invites |
| 4 | **Owner** | Same CHECK constraint | Admin rights + workspace deletion + workspace metadata updates | Sole permission to delete the workspace; atomic workspace bootstrap |

**Auth channels** (Source: `lib/api/auth.ts:7–10`):
- **Cookie session** (browser via Supabase GoTrue): no scopes, RLS-enforced — used by all four roles in the web UI
- **Bearer PAT** (CLI/CI): scoped (`atc:read`, `atc:write`, `run:execute`, `workspace:admin`) — used by members+ for CI/CD and AI agent integration

---

## 2. Persona per Role

### 2.1 Viewer — Read-Only Observer

#### Identity
A stakeholder who needs visibility into test specifications and results but does not author or modify content. Could be a project manager, a client-side QA lead auditing deliverables, or a junior team member in a read-only onboarding phase.

#### Goals
- Browse projects, modules, ATCs, user stories, and acceptance criteria
- Review ATC statuses (`pass`/`fail`/`blocked`/`skipped`/`running`/`unrun`) and step content
- View workspace member list (only their own membership)
- Read workspace-scoped feature flags

#### Pain Points
- **Cannot create or edit anything**: INSERT/UPDATE/DELETE is rejected at the database level on all project-scoped tables
  - Source: `bunkai_can_write_workspace()` helper checks `role in ('member','admin','owner')` — migration 0005:42–49
  - Viewer is excluded from this set
- Cannot see the full member list (only their own row)
  - Source: `workspace_members_select_self_or_admin` policy — migration 0005:127–131 — allows self OR admin/owner
- Cannot see workspace invites
  - Source: `workspace_invites_select_admin` policy requires `bunkai_is_workspace_admin(workspace_id)` — migration 0010:41–45
- Cannot create PATs for CLI/CI access (tokens are user-scoped)
  - Source: `access_tokens_insert_own` policy — `auth.uid() = user_id` — migration 0008:47–48. A viewer CAN create a token (it's user-scoped, not role-gated), but it doesn't grant write access since RLS still applies

#### Feature Access Table

| Entity | SELECT | INSERT | UPDATE | DELETE | Source (RLS policy) |
|--------|--------|--------|--------|--------|---------------------|
| Workspaces | Read own | No | No | No | migration 0005:107–121 |
| Projects | Read all in workspace | No | No | No | migration 0005:152–168 |
| Modules | Read all in workspace | No | No | No | migration 0005:174–220 |
| User Stories | Read all in workspace | No | No | No | migration 0005:226–277 |
| Acceptance Criteria | Read all in workspace | No | No | No | migration 0005:283–339 |
| ATCs | Read all in workspace | No | No | No | migration 0005:345–391 |
| ATC Steps | Read all in workspace | No | No | No | migration 0005:397–448 |
| ATC Assertions | Read all in workspace | No | No | No | migration 0005:454–505 |
| ATC↔AC Links | Read all in workspace | No | No | No | migration 0005:511–562 |
| Workspace Members | Self only | No | No | No | migration 0005:127–131 |
| Workspace Invites | No access | No | No | No | migration 0010:41–45 |
| Access Tokens | Own tokens only | Own only | Own only | No DELETE | migration 0008:44–53 |
| Activity Log | Read workspace-scoped | No | No | No | migration 0009:100–107 |
| Feature Flags | Read global + workspace-scoped | No | No | No | migration 0009:142–157 |
| User View State | Own only | Own only | Own only | Own only | migration 0009:179–202 |
| Idempotency Keys | Own only | Own only | Own only | No | migration 0009:53–73 |
| Secret Tables | No access | No access | No access | No access | migration 0011:31,50,68 |

#### User Journey Summary
1. Receives invitation link → accepts invite → assigned `viewer` role
2. Browses to project dashboard → sees module tree with ATC counts
3. Clicks into an ATC → reads steps, assertions, linked acceptance criteria
4. Checks ATC statuses to understand test coverage
5. Cannot edit, create, or delete any content

#### Profile Attributes

| Attribute | Value |
|-----------|-------|
| Auth method | Magic link (cookie session) |
| Scopes | None (cookie sessions are unscoped — Source: `lib/api/auth.ts:41–44`) |
| Workspace visibility | Own workspaces only (RLS via workspace_members join) |
| Mutation rights | None on any entity |
| Typical session | Read-browse, consume test reports |

#### Representative Quote (inferred)
> "I can see all the ATCs and their statuses — that's exactly what I need for the audit. I don't need edit access."

---

### 2.2 Member — Standard Read/Write

#### Identity
The primary authoring role. QA engineers and developers who create, edit, and organize test cases within projects. This is the default role assigned when inviting a teammate (Source: `workspace_invites.role DEFAULT 'member'` — migration 0010:17).

#### Goals
- Create and edit ATCs with steps and assertions
- Organize projects, modules, and user stories
- Link ATCs to acceptance criteria
- Tag ATCs and search via full-text search (GIN index on `atcs.tsv`)
- Create Personal Access Tokens for CLI/CI integration
- View workspace activity log
- Persist personal view state (collapsed trees, filters)

#### Pain Points
- **Cannot manage team members**: adding, removing, or changing roles of other members requires admin
  - Source: `workspace_members_insert_admin` policy — migration 0005:133–136 — requires `bunkai_is_workspace_admin()`
- **Cannot issue or revoke invites**: invite management is admin-only
  - Source: `workspace_invites_insert_admin` policy — migration 0010:48–52
- **Cannot update workspace metadata** (name, slug, plan): owner-only
  - Source: `workspaces_update_owner` policy — migration 0005:110–114
- **ATC deletion prevention**: cannot delete a user story that has ATCs referencing it (FK RESTRICT)
  - Source: `atcs.user_story_id REFERENCES user_stories(id) ON DELETE RESTRICT` — migration 0004:57
- **Module tree depth cap**: max 6 levels; exceeding it fails at CHECK constraint
  - Source: `modules_path_depth_max_6` constraint — migration 0002:119–120

#### Feature Access Table

| Entity | SELECT | INSERT | UPDATE | DELETE | Source (RLS policy) |
|--------|--------|--------|--------|--------|---------------------|
| Workspaces | Read own | No | No | No | migration 0005:107–121 |
| Projects | Read all | Yes | Yes | Yes | migration 0005:152–168 |
| Modules | Read all | Yes | Yes | Yes | migration 0005:174–220 |
| User Stories | Read all | Yes | Yes | Yes | migration 0005:226–277 |
| Acceptance Criteria | Read all | Yes | Yes | Yes | migration 0005:283–339 |
| ATCs | Read all | Yes | Yes | Yes | migration 0005:345–391 |
| ATC Steps | Read all | Yes | Yes | Yes | migration 0005:397–448 |
| ATC Assertions | Read all | Yes | Yes | Yes | migration 0005:454–505 |
| ATC↔AC Links | Read all | Yes | Yes | Yes | migration 0005:511–562 |
| Workspace Members | Self only | No | No | No | migration 0005:127–131 |
| Workspace Invites | No access | No | No | No | migration 0010:41–52 |
| Access Tokens | Own tokens only | Own only | Own only | No DELETE | migration 0008:44–53 |
| Activity Log | Read workspace-scoped | No | No | No | migration 0009:100–107 |
| Feature Flags | Read global + workspace-scoped | No | No | No | migration 0009:142–157 |
| User View State | Own only | Own only | Own only | Own only | migration 0009:179–202 |
| Idempotency Keys | Own only | Own only | Own only | No | migration 0009:53–73 |
| Secret Tables | No access | No access | No access | No access | migration 0011:31,50,68 |

#### User Journey Summary
1. Receives invitation → assigned `member` role (default)
2. Creates or navigates to project → creates module hierarchy
3. Creates user stories in modules → defines acceptance criteria
4. Creates ATC linked to story + ACs → authors steps and assertions via Monaco editor
5. Tags ATCs for searchability → searches via full-text GIN index
6. Issues PAT with `atc:read atc:write` scopes → uses in CI pipeline
7. Checks activity log to audit recent changes

#### Profile Attributes

| Attribute | Value |
|-----------|-------|
| Auth method | Magic link (cookie session) or Bearer PAT |
| Scopes (PAT) | `atc:read`, `atc:write`, `run:execute` (user-chosen on token creation) |
| Workspace visibility | Own workspaces only (RLS) |
| Mutation rights | Full CRUD on project-scoped entities |
| Typical session | Authoring ATCs, organizing test hierarchy |

#### Representative Quote (inferred)
> "I just mapped 15 user stories to ATCs. Now I need a PAT so our CI pipeline can trigger the test suite on every PR."

---

### 2.3 Admin — Team Manager

#### Identity
A team lead or senior QA engineer responsible for managing the workspace roster and ensuring the test hierarchy stays organized. Has all member capabilities plus personnel management.

#### Goals
- All member goals (author ATCs, organize projects, issue PATs)
- Invite new team members and assign roles (`viewer`, `member`, `admin`)
- Revoke pending invitations
- Change member roles (promote/demote)
- Suspend or remove members
- View the full workspace member list (not just their own row)
- View and manage workspace invites (pending, accepted, revoked, expired)
- Read the full activity log for workspace audit

#### Pain Points
- **Cannot delete the workspace**: only the owner can
  - Source: `workspaces_delete_owner` policy — migration 0005:116–118
- **Cannot change workspace metadata** (name, slug, plan): owner-only
  - Source: `workspaces_update_owner` policy — migration 0005:110–114
- **Cannot invite someone as owner**: the `workspace_invites.role` CHECK constraint only allows `viewer`, `member`, `admin`
  - Source: migration 0010:18 — `check (role in ('viewer','member','admin'))`
- **No access to secret tables**: token hashes, invite token hashes, magic link hashes are all service_role-only
  - Source: migration 0011:31,50,68 — `revoke all on ... from anon, authenticated, qa_inspector_ro, qa_inspector_rw`

#### Feature Access Table

| Entity | SELECT | INSERT | UPDATE | DELETE | Source (RLS policy) |
|--------|--------|--------|--------|--------|---------------------|
| Workspaces | Read own | No | No | No | migration 0005:107–121 |
| Projects | Read all | Yes | Yes | Yes | migration 0005:152–168 |
| Modules | Read all | Yes | Yes | Yes | migration 0005:174–220 |
| User Stories | Read all | Yes | Yes | Yes | migration 0005:226–277 |
| Acceptance Criteria | Read all | Yes | Yes | Yes | migration 0005:283–339 |
| ATCs | Read all | Yes | Yes | Yes | migration 0005:345–391 |
| ATC Steps | Read all | Yes | Yes | Yes | migration 0005:397–448 |
| ATC Assertions | Read all | Yes | Yes | Yes | migration 0005:454–505 |
| ATC↔AC Links | Read all | Yes | Yes | Yes | migration 0005:511–562 |
| **Workspace Members** | **Full list** | **Yes** | **Yes** | **Yes** | migration 0005:127–146 |
| **Workspace Invites** | **Full list** | **Yes** | **Yes** | **Yes** | migration 0010:41–68 |
| Access Tokens | Own tokens only | Own only | Own only | No DELETE | migration 0008:44–53 |
| Activity Log | Read workspace-scoped | No | No | No | migration 0009:100–107 |
| Feature Flags | Read global + workspace-scoped | No | No | No | migration 0009:142–157 |
| User View State | Own only | Own only | Own only | Own only | migration 0009:179–202 |
| Idempotency Keys | Own only | Own only | Own only | No | migration 0009:53–73 |
| Secret Tables | No access | No access | No access | No access | migration 0011:31,50,68 |

**Bold rows** indicate capabilities unique to admin (and owner) versus member.

#### User Journey Summary
1. Navigates to Workspace Members page → sees full roster with roles and statuses
2. Invites new teammate by email → assigns `member` role → invitation valid 7 days (Source: migration 0010:22)
3. Promotes a member to admin → updates `workspace_members.role`
4. Suspends inactive member → sets `status = 'suspended'`
5. Revokes a pending invitation → sets `revoked_at` timestamp
6. Reviews activity log to audit who changed what
7. Switches back to ATC authoring for their own testing work

#### Profile Attributes

| Attribute | Value |
|-----------|-------|
| Auth method | Magic link (cookie session) or Bearer PAT |
| Scopes (PAT) | `atc:read`, `atc:write`, `run:execute`, `workspace:admin` |
| Workspace visibility | Own workspaces only (RLS) |
| Mutation rights | Full CRUD on project entities + member/invite management |
| Typical session | Member management + ATC authoring |

#### Representative Quote (inferred)
> "I need to add two new QA engineers to the project and make sure they have the right access. Also, that pending invite from last week expired — let me reissue it."

---

### 2.4 Owner — Workspace Creator

#### Identity
The user who bootstrapped the workspace. In the current MVP there is exactly one owner per workspace (set during bootstrap via `bunkai_bootstrap_workspace` RPC). This role carries full administrative rights plus the irreversible power to delete the entire workspace and all its data.

#### Goals
- All admin goals (author ATCs, manage members, issue invites)
- Update workspace metadata (name, slug) — plan field exists but mutation is not yet gated
- Delete the workspace (CASCADE deletes all projects, modules, ATCs, members, invites, tokens)
- The only role that can perform workspace-level destructive operations

#### Pain Points
- **Single point of failure**: only one owner per workspace in MVP — if they leave, no built-in ownership transfer mechanism
  - Source: bootstrap RPC inserts exactly one `owner` row — migration 0006:49–50
- **Cannot transfer ownership**: `workspace_members_update_admin` policy limits role changes to admin/owner callers, but there is no `owner` in the CHECK constraint for invites
  - Source: `workspace_invites.role CHECK` only allows viewer/member/admin — migration 0010:18 — meaning an owner cannot be invited; ownership must be set directly
- **No recovery from accidental delete**: workspace deletion CASCADEs to all child entities
  - Source: all FK constraints use `ON DELETE CASCADE` from workspaces — migration 0001:40,42; migration 0002:19; etc.

#### Feature Access Table

| Entity | SELECT | INSERT | UPDATE | DELETE | Source (RLS policy) |
|--------|--------|--------|--------|--------|---------------------|
| **Workspaces** | Read own | No (RPC only) | **Yes (owner only)** | **Yes (owner only)** | migration 0005:107–121 |
| Projects | Read all | Yes | Yes | Yes | migration 0005:152–168 |
| Modules | Read all | Yes | Yes | Yes | migration 0005:174–220 |
| User Stories | Read all | Yes | Yes | Yes | migration 0005:226–277 |
| Acceptance Criteria | Read all | Yes | Yes | Yes | migration 0005:283–339 |
| ATCs | Read all | Yes | Yes | Yes | migration 0005:345–391 |
| ATC Steps | Read all | Yes | Yes | Yes | migration 0005:397–448 |
| ATC Assertions | Read all | Yes | Yes | Yes | migration 0005:454–505 |
| ATC↔AC Links | Read all | Yes | Yes | Yes | migration 0005:511–562 |
| Workspace Members | Full list | Yes | Yes | Yes | migration 0005:127–146 |
| Workspace Invites | Full list | Yes | Yes | Yes | migration 0010:41–68 |
| Access Tokens | Own tokens only | Own only | Own only | No DELETE | migration 0008:44–53 |
| Activity Log | Read workspace-scoped | No | No | No | migration 0009:100–107 |
| Feature Flags | Read global + workspace-scoped | No | No | No | migration 0009:142–157 |
| User View State | Own only | Own only | Own only | Own only | migration 0009:179–202 |
| Idempotency Keys | Own only | Own only | Own only | No | migration 0009:53–73 |
| Secret Tables | No access | No access | No access | No access | migration 0011:31,50,68 |

**Bold rows** indicate capabilities unique to owner versus admin.

#### User Journey Summary
1. Visits `/login` → enters email → receives magic link → authenticates
2. No workspace exists → redirected to onboarding → enters workspace slug and name
3. `bunkai_bootstrap_workspace(slug, name)` RPC atomically creates workspace + owner membership (Source: migration 0006:18–54)
4. Creates first project → creates module tree → invites team members as admin/member/viewer
5. Manages workspace settings (rename, update slug)
6. If workspace is no longer needed → deletes workspace (CASCADE destroys all data)

#### Profile Attributes

| Attribute | Value |
|-----------|-------|
| Auth method | Magic link (cookie session) via Supabase GoTrue |
| Scopes (PAT) | `atc:read`, `atc:write`, `run:execute`, `workspace:admin` |
| Workspace visibility | Own workspaces only (RLS) |
| Mutation rights | Universal within workspace (including workspace deletion) |
| Typical session | Workspace bootstrap, team onboarding, workspace lifecycle management |

#### Representative Quote (inferred)
> "I bootstrapped this workspace for our team. I need to make sure I assign at least one admin before I go on leave — I'm the only one who can delete the workspace, but someone needs to manage the roster while I'm out."

---

## 3. Role Hierarchy

```mermaid
graph TD
    Owner["👑 Owner<br/>Workspace delete + metadata update<br/>Source: migration 0005:110-118"]
    Admin["🔧 Admin<br/>Member management + invite issuance<br/>Source: migration 0005:127-146, 0010:41-68"]
    Member["✏️ Member<br/>Full CRUD on projects/ATCs/stories<br/>Source: migration 0005: bunkai_can_write_workspace()"]
    Viewer["👁️ Viewer<br/>Read-only across all entities<br/>Source: migration 0005: bunkai_is_workspace_member() — SELECT only"]

    Owner --> Admin
    Admin --> Member
    Member --> Viewer

    style Owner fill:#1a1a2e,stroke:#e94560,color:#fff
    style Admin fill:#1a1a2e,stroke:#f5a623,color:#fff
    style Member fill:#1a1a2e,stroke:#4ecdc4,color:#fff
    style Viewer fill:#1a1a2e,stroke:#6c757d,color:#fff
```

**Inheritance rule**: Each role inherits all capabilities of roles below it. Owner ⊇ Admin ⊇ Member ⊇ Viewer. The RLS helper functions encode this explicitly:
- `bunkai_can_write_workspace()`: `role IN ('member','admin','owner')` — Source: migration 0005:42–49
- `bunkai_is_workspace_admin()`: `role IN ('admin','owner')` — Source: migration 0005:52–67
- `bunkai_is_workspace_owner()`: `role = 'owner'` — Source: migration 0005:69–84

**Role assignment**: Owners are created atomically during workspace bootstrap (Source: migration 0006:49–50). All other roles are assigned via workspace invites (Source: migration 0010:18 — invite `role` CHECK allows viewer/member/admin; owner cannot be invited) or direct `workspace_members` INSERT by an admin/owner.

---

## 4. Permission Matrix

C = Create (INSERT), R = Read (SELECT), U = Update (UPDATE), D = Delete (DELETE), — = No access

| Entity | Operation | Viewer | Member | Admin | Owner | Source |
|--------|-----------|--------|--------|-------|-------|--------|
| **Workspaces** | R | ✓ | ✓ | ✓ | ✓ | migration 0005:107–108 — `bunkai_is_workspace_member(id)` |
| | C | — | — | — | — (RPC) | migration 0006 — `bunkai_bootstrap_workspace` RPC, authenticated only |
| | U | — | — | — | ✓ | migration 0005:110–114 — `bunkai_is_workspace_owner(id)` |
| | D | — | — | — | ✓ | migration 0005:116–118 — `bunkai_is_workspace_owner(id)` |
| **Projects** | R | ✓ | ✓ | ✓ | ✓ | migration 0005:152–154 — `bunkai_is_workspace_member(workspace_id)` |
| | C | — | ✓ | ✓ | ✓ | migration 0005:156–158 — `bunkai_can_write_workspace(workspace_id)` |
| | U | — | ✓ | ✓ | ✓ | migration 0005:160–164 — `bunkai_can_write_workspace(workspace_id)` |
| | D | — | ✓ | ✓ | ✓ | migration 0005:166–168 — `bunkai_can_write_workspace(workspace_id)` |
| **Modules** | R | ✓ | ✓ | ✓ | ✓ | migration 0005:174–182 — `bunkai_is_workspace_member(p.workspace_id)` via projects |
| | C | — | ✓ | ✓ | ✓ | migration 0005:184–192 — `bunkai_can_write_workspace(p.workspace_id)` |
| | U | — | ✓ | ✓ | ✓ | migration 0005:194–210 — `bunkai_can_write_workspace(p.workspace_id)` |
| | D | — | ✓ | ✓ | ✓ | migration 0005:212–220 — `bunkai_can_write_workspace(p.workspace_id)` |
| **User Stories** | R | ✓ | ✓ | ✓ | ✓ | migration 0005:226–235 — `bunkai_is_workspace_member(p.workspace_id)` via modules→projects |
| | C | — | ✓ | ✓ | ✓ | migration 0005:237–246 — `bunkai_can_write_workspace(p.workspace_id)` |
| | U | — | ✓ | ✓ | ✓ | migration 0005:248–266 — `bunkai_can_write_workspace(p.workspace_id)` |
| | D | — | ✓ | ✓ | ✓ | migration 0005:268–277 — `bunkai_can_write_workspace(p.workspace_id)` |
| **Acceptance Criteria** | R | ✓ | ✓ | ✓ | ✓ | migration 0005:283–293 — `bunkai_is_workspace_member(p.workspace_id)` via stories→modules→projects |
| | C | — | ✓ | ✓ | ✓ | migration 0005:295–305 — `bunkai_can_write_workspace(p.workspace_id)` |
| | U | — | ✓ | ✓ | ✓ | migration 0005:307–326 — `bunkai_can_write_workspace(p.workspace_id)` |
| | D | — | ✓ | ✓ | ✓ | migration 0005:329–339 — `bunkai_can_write_workspace(p.workspace_id)` |
| **ATCs** | R | ✓ | ✓ | ✓ | ✓ | migration 0005:345–353 — `bunkai_is_workspace_member(p.workspace_id)` via projects |
| | C | — | ✓ | ✓ | ✓ | migration 0005:355–363 — `bunkai_can_write_workspace(p.workspace_id)` |
| | U | — | ✓ | ✓ | ✓ | migration 0005:365–381 — `bunkai_can_write_workspace(p.workspace_id)` |
| | D | — | ✓ | ✓ | ✓ | migration 0005:383–391 — `bunkai_can_write_workspace(p.workspace_id)` |
| **ATC Steps** | R | ✓ | ✓ | ✓ | ✓ | migration 0005:397–406 — via atcs→projects |
| | C | — | ✓ | ✓ | ✓ | migration 0005:408–417 — `bunkai_can_write_workspace(p.workspace_id)` |
| | U | — | ✓ | ✓ | ✓ | migration 0005:419–437 — `bunkai_can_write_workspace(p.workspace_id)` |
| | D | — | ✓ | ✓ | ✓ | migration 0005:439–448 — `bunkai_can_write_workspace(p.workspace_id)` |
| **ATC Assertions** | R | ✓ | ✓ | ✓ | ✓ | migration 0005:454–463 — via atcs→projects |
| | C | — | ✓ | ✓ | ✓ | migration 0005:465–474 — `bunkai_can_write_workspace(p.workspace_id)` |
| | U | — | ✓ | ✓ | ✓ | migration 0005:476–494 — `bunkai_can_write_workspace(p.workspace_id)` |
| | D | — | ✓ | ✓ | ✓ | migration 0005:496–505 — `bunkai_can_write_workspace(p.workspace_id)` |
| **ATC↔AC Links** | R | ✓ | ✓ | ✓ | ✓ | migration 0005:511–520 — via atcs→projects |
| | C | — | ✓ | ✓ | ✓ | migration 0005:522–531 — `bunkai_can_write_workspace(p.workspace_id)` |
| | U | — | ✓ | ✓ | ✓ | migration 0005:533–551 — `bunkai_can_write_workspace(p.workspace_id)` |
| | D | — | ✓ | ✓ | ✓ | migration 0005:553–562 — `bunkai_can_write_workspace(p.workspace_id)` |
| **Workspace Members** | R | Self | Self | Full list | Full list | migration 0005:127–131 — self OR `bunkai_is_workspace_admin(workspace_id)` |
| | C | — | — | ✓ | ✓ | migration 0005:133–136 — `bunkai_is_workspace_admin(workspace_id)` |
| | U | — | — | ✓ | ✓ | migration 0005:138–142 — `bunkai_is_workspace_admin(workspace_id)` |
| | D | — | — | ✓ | ✓ | migration 0005:144–146 — `bunkai_is_workspace_admin(workspace_id)` |
| **Workspace Invites** | R | — | — | ✓ | ✓ | migration 0010:41–45 — `bunkai_is_workspace_admin(workspace_id)` |
| | C | — | — | ✓ | ✓ | migration 0010:48–52 — `bunkai_is_workspace_admin(workspace_id)` |
| | U | — | — | ✓ | ✓ | migration 0010:56–61 — `bunkai_is_workspace_admin(workspace_id)` |
| | D | — | — | ✓ | ✓ | migration 0010:64–68 — `bunkai_is_workspace_admin(workspace_id)` |
| **Access Tokens (PATs)** | R | Own | Own | Own | Own | migration 0008:44–45 — `auth.uid() = user_id` |
| | C | Own | Own | Own | Own | migration 0008:47–48 — `auth.uid() = user_id` |
| | U | Own | Own | Own | Own | migration 0008:50–51 — `auth.uid() = user_id` |
| | D | — | — | — | — | migration 0008:53 — no DELETE policy; revoke via UPDATE `revoked_at` |
| **Activity Log** | R (workspace) | ✓ | ✓ | ✓ | ✓ | migration 0009:100–107 — `bunkai_is_workspace_member(workspace_id)` |
| | C/U/D | — | — | — | — | migration 0009:109 — no client write policies (service_role writes) |
| **Feature Flags** | R (global) | ✓* | ✓* | ✓* | ✓* | migration 0009:142–146 — any authenticated user |
| | R (workspace) | ✓ | ✓ | ✓ | ✓ | migration 0009:149–157 — `bunkai_is_workspace_member(workspace_id)` |
| | C/U/D | — | — | — | — | migration 0009:159–160 — no client write policies |
| **User View State** | R | Own | Own | Own | Own | migration 0009:179–182 — `user_id = auth.uid()` |
| | C | Own | Own | Own | Own | migration 0009:185–189 — `user_id = auth.uid()` |
| | U | Own | Own | Own | Own | migration 0009:191–196 — `user_id = auth.uid()` |
| | D | Own | Own | Own | Own | migration 0009:198–202 — `user_id = auth.uid()` |
| **Idempotency Keys** | R | Own | Own | Own | Own | migration 0009:53–57 — `user_id = auth.uid()` |
| | C | Own | Own | Own | Own | migration 0009:62–66 — `user_id = auth.uid()` |
| | U | Own | Own | Own | Own | migration 0009:68–73 — `user_id = auth.uid()` |
| **Secret Tables** | R/C/U/D | — | — | — | — | migration 0011:31,50,68 — `revoke all from anon, authenticated, qa_inspector_ro, qa_inspector_rw` |

\* Feature flag global read: available to ANY authenticated user regardless of workspace membership — Source: migration 0009:142–146.

---

## 5. Discovery Gaps

- [ ] **Ownership transfer**: No mechanism exists in MVP to transfer ownership from one user to another. The `workspace_invites.role` CHECK constraint excludes `owner` (Source: migration 0010:18). If the sole owner leaves the organization, workspace deletion becomes impossible without direct database intervention.
- [ ] **Plan tier enforcement**: The `workspaces.plan` column supports `community`, `cloud`, `enterprise` (Source: migration 0001:33), but no application-level feature gating or rate-limiting logic was found. All roles have identical access regardless of plan.
- [ ] **Suspended member behavior**: `workspace_members.status` includes `suspended` (Source: migration 0001:46), but the RLS helpers only check `status = 'active'` (Source: migration 0005:31,48,64,82). A suspended member would silently lose all access. No UI indicator or notification flow for suspension was detected.
- [ ] **Invite acceptance without account**: The invite flow assumes the invitee already has a Supabase auth account. The scenario where an admin invites an email not yet registered with Supabase is not handled in the current schema.
- [ ] **Cross-workspace access**: A user can be a member of multiple workspaces with different roles. The current UI route structure (`/workspaces/[id]/`) suggests workspace switching, but no cross-workspace enumeration endpoint was found.
- [ ] **PAT `workspace:admin` scope**: The scope exists in the CHECK constraint (Source: migration 0008:35) but `lib/api/auth.ts` does not reference it separately — it is available as a user-defined scope on token creation but no endpoint currently gates on it distinctly from the `bunkai_can_write_workspace()` RLS helper.
- [ ] **Activity log retention**: No cleanup mechanism or retention policy exists for `activity_log`. The table has no `expires_at` or TTL column (Source: migration 0009:79–88).
- [ ] **`qa_inspector_ro` / `qa_inspector_rw` database roles**: Referenced in migration 0011 as explicitly REVOKEd from secret tables, but their creation and privilege grants are not defined in any committed migration. These are DB-level roles, not workspace_members roles.

---

## 6. QA Relevance

### 6.1 Test Account Requirements

The `.env.example` (Source: `D:\upex\projects\bunkai\upex-bunkai-tms\.env.example`) defines only `STAGING_USER_EMAIL`/`STAGING_USER_PASSWORD` — a single test account without role specification. For comprehensive RBAC testing, the following accounts are needed:

| Account | Role | Workspace | Purpose |
|---------|------|-----------|---------|
| `qa-viewer@` | viewer | Shared QA workspace | Verify read-only access; confirm mutations return 403 |
| `qa-member@` | member | Shared QA workspace | Verify CRUD on ATCs, stories, modules; confirm member mgmt denied |
| `qa-admin@` | admin | Shared QA workspace | Verify member/invite management; confirm workspace delete denied |
| `qa-owner@` | owner | Dedicated QA workspace | Verify workspace delete; confirm full member roster visibility |
| `qa-nomember@` | (none) | No workspace | Verify all RLS policies reject access (not an active member) |
| `qa-suspended@` | viewer/member (suspended) | Shared QA workspace | Verify `status = 'suspended'` blocks all RLS checks |

**Note**: Each test account needs a separate Supabase auth user. The current `.env.example` has no variable slots for role-specific accounts. Recommendation: add `QA_VIEWER_EMAIL`, `QA_MEMBER_EMAIL`, `QA_ADMIN_EMAIL`, `QA_OWNER_EMAIL`, `QA_NOMEMBER_EMAIL`, `QA_SUSPENDED_EMAIL` with corresponding passwords.

### 6.2 Critical Persona Flows

| Flow | Roles Involved | Test Priority | Risk |
|------|---------------|---------------|------|
| **Workspace bootstrap** → first user creates workspace, becomes owner | unauthenticated → owner | HIGH | Entry point; failure blocks all other flows |
| **Invite → accept** → admin invites viewer, viewer accepts | admin, viewer | HIGH | Primary onboarding path |
| **ATC authoring** → member creates ATC with steps + assertions + AC links | member | HIGH | Core product value |
| **Role promotion** → admin promotes member to admin | admin, member | HIGH | Escalation path; verify old role ceases, new role activates immediately |
| **Viewer isolation** → viewer attempts INSERT on ATC, receives 403 | viewer | HIGH | Security boundary |
| **Cross-workspace isolation** → member of workspace A tries to read workspace B | member (workspace A) | HIGH | Multi-tenancy boundary |
| **Workspace deletion** → owner deletes workspace, CASCADE verified | owner | MEDIUM | Irreversible; verify all child entities vanish |
| **PAT issuance + revocation** → member creates PAT, uses in CI, revokes | member | MEDIUM | Dual-mode auth path |
| **Suspension** → admin suspends member, member's tokens/cookies stop working | admin, member | MEDIUM | Verify `status = 'suspended'` blocks RLS |
| **Invite expiry** → 7-day invite expires, invitee cannot accept | admin, viewer | LOW | Verify `expires_at < now()` blocks acceptance |

### 6.3 Edge Cases

| Edge Case | Roles Affected | Source of Constraint | Test Strategy |
|-----------|---------------|---------------------|---------------|
| **Viewer creates PAT with `atc:write` scope** — token is issued but RLS still blocks writes | viewer | `access_tokens` RLS: `auth.uid() = user_id` allows PAT creation regardless of role (migration 0008:47–48); but `bunkai_can_write_workspace()` excludes viewer (migration 0005:42–49) | Create PAT as viewer with write scopes → use PAT → verify 403 on all mutations |
| **Module tree depth = 7** → INSERT rejected by CHECK constraint | member, admin, owner | `modules_path_depth_max_6` CHECK (migration 0002:119–120) | Attempt to create module at depth 7 → verify constraint violation |
| **Delete story with linked ATCs** → rejected by FK RESTRICT | member, admin, owner | `atcs.user_story_id REFERENCES user_stories(id) ON DELETE RESTRICT` (migration 0004:57) | Create ATC linked to story → attempt DELETE story → verify RESTRICT error |
| **Promote last admin to viewer** → no admins remain, member management becomes impossible | admin | No constraint prevents this; `workspace_members_update_admin` allows admin to change any role (migration 0005:138–142) | Promote sole admin to viewer → verify no admin remains → member management impossible |
| **Owner self-demotes** → workspace becomes ownerless | owner | `workspace_members_update_admin` allows owner to change their own role (no self-demotion guard) | Owner changes own role to member → verify workspace has no owner → delete impossible |
| **Expired invite re-acceptance** → acceptance should fail after 7 days | viewer, member, admin (invitee) | `expires_at = now() + interval '7 days'` (migration 0010:22) | Issue invite → wait/advance clock past 7 days → attempt accept → verify rejection |
| **Duplicate workspace slug** → bootstrap RPC rejects with 23505 | unauthenticated → owner | UNIQUE constraint on `workspaces.slug` (migration 0001:29) | Bootstrap workspace with existing slug → verify unique violation |
| **PAT with only `atc:read` used for write** → token scope rejected at middleware | member (PAT holder) | `requireScopeOrCookie()` in `lib/api/auth.ts:53–59` | Issue PAT with `atc:read` only → attempt POST /api/v1/atcs → verify 403 |
| **Self-hosted instance connection** → `api_url` must match NEXT_PUBLIC_APP_URL for cookie auth | any | `NEXT_PUBLIC_APP_URL` in `.env.example:131` | Point PAT at wrong instance → verify auth rejection |
| **Secret table isolation** → `qa_inspector_ro`/`qa_inspector_rw` cannot read token hashes | (DB roles, not app roles) | `revoke all on ... from qa_inspector_ro, qa_inspector_rw` (migration 0011:31,50,68) | Connect as qa_inspector_ro → SELECT from access_token_secrets → verify permission denied |

