# Domain Glossary — Bunkai TMS

> Generated: 2026-07-16
> Sources: supabase/migrations/, lib/types.ts, lib/types/supabase.ts, app/ route structure

## Core Entities

### Workspace
| Technical Name | Business Name | Description | Table | Key Attributes | Found In |
|---------------|---------------|-------------|-------|----------------|----------|
| Workspace | Workspace / Organization | Top-level tenant boundary. All projects, members, and tokens are scoped to a workspace. | `workspaces` | id, slug, name, owner_user_id, plan | lib/types.ts:8 |

**Relationships**:
- Has many Projects (CASCADE delete)
- Has many WorkspaceMembers (CASCADE delete)
- Has many WorkspaceInvites
- Has many AccessTokens (optional — tokens can also be unscoped)
- Has many FeatureFlags (optional — flags can also be global)
- Belongs to owner (auth.users)

**JSON Example**:
```json
{
  "id": "uuid",
  "slug": "my-team",
  "name": "My Team",
  "owner_user_id": "uuid",
  "plan": "community"
}
```

---

### Project
| Technical Name | Business Name | Description | Table | Key Attributes | Found In |
|---------------|---------------|-------------|-------|----------------|----------|
| Project | Project | An application or system under test. Contains modules (test hierarchy). | `projects` | id, workspace_id, slug, name, description | lib/types.ts:14 |

**Relationships**:
- Belongs to Workspace
- Has many Modules (CASCADE delete)
- Has many ATCs (CASCADE delete)
- United que constraint UNIQUE(workspace_id, slug)

---

### Module
| Technical Name | Business Name | Description | Table | Key Attributes | Found In |
|---------------|---------------|-------------|-------|----------------|----------|
| Module | Module / Test Folder | A node in the test organization tree. Self-referential, max depth 6. | `modules` | id, project_id, parent_module_id, path, name, position | lib/types.ts:20, lib/tree.ts |

**Relationships**:
- Belongs to Project
- Belongs to parent Module (self-referential, optional)
- Has many child Modules
- Has many UserStories (CASCADE delete)
- United constraint UNIQUE(project_id, path)

---

### UserStory
| Technical Name | Business Name | Description | Table | Key Attributes | Found In |
|---------------|---------------|-------------|-------|----------------|----------|
| UserStory | User Story | A business requirement unit. Links to external issue tracker via external_id/external_url. | `user_stories` | id, module_id, title, description, external_id, external_url | lib/types.ts:67 |

**Relationships**:
- Belongs to Module
- Has many AcceptanceCriteria (CASCADE delete)
- Has many ATCs (RESTRICT delete — cannot delete story if ATCs reference it)

---

### AcceptanceCriterion
| Technical Name | Business Name | Description | Table | Key Attributes | Found In |
|---------------|---------------|-------------|-------|----------------|----------|
| AcceptanceCriterion | Acceptance Criterion (AC) | A single verifiable condition a user story must satisfy. | `acceptance_criteria` | id, user_story_id, title, description, position | lib/types.ts:74 |

**Relationships**:
- Belongs to UserStory
- Linked to ATCs via atc_acceptance_criteria (M:N)

---

### ATC (Acceptance Test Case)
| Technical Name | Business Name | Description | Table | Key Attributes | Found In |
|---------------|---------------|-------------|-------|----------------|----------|
| Atc | Acceptance Test Case (ATC) | The core entity. A test case with steps, assertions, layer classification, and status tracking. | `atcs` | id, project_id, module_id, user_story_id, slug, title, layer, version, status, tags, tsv | lib/types.ts:28 |

**Relationships**:
- Belongs to Project
- Belongs to Module
- Belongs to UserStory (RESTRICT delete)
- Has many AtcSteps (CASCADE delete)
- Has many AtcAssertions (CASCADE delete)
- Linked to AcceptanceCriteria via atc_acceptance_criteria (M:N)

---

### AtcStep
| Technical Name | Business Name | Description | Table | Key Attributes | Found In |
|---------------|---------------|-------------|-------|----------------|----------|
| AtcStep | Test Step | A single action in a test case. Contains content, optional input data, and expected outcome. | `atc_steps` | id, atc_id, position, content, input_data, expected | lib/types.ts:48 |

---

### AtcAssertion
| Technical Name | Business Name | Description | Table | Key Attributes | Found In |
|---------------|---------------|-------------|-------|----------------|----------|
| AtcAssertion | Test Assertion | A verification statement in a test case. | `atc_assertions` | id, atc_id, position, content | lib/types.ts:54 |

---

### AccessToken (PAT)
| Technical Name | Business Name | Description | Table | Key Attributes | Found In |
|---------------|---------------|-------------|-------|----------------|----------|
| AccessToken | Personal Access Token (PAT) | Bearer token for CLI/API/CI access. Secret hash stored in sibling table for isolation. | `access_tokens` | id, user_id, workspace_id, name, token_prefix, scopes, expires_at, revoked_at | lib/types.ts:84 |

---

### WorkspaceMember
| Technical Name | Business Name | Description | Table | Key Attributes | Found In |
|---------------|---------------|-------------|-------|----------------|----------|
| WorkspaceMember | Team Member | A user's membership in a workspace with role and status. | `workspace_members` | workspace_id, user_id, role, status | lib/types.ts:95 |

---

### WorkspaceInvite
| Technical Name | Business Name | Description | Table | Key Attributes | Found In |
|---------------|---------------|-------------|-------|----------------|----------|
| WorkspaceInvite | Invitation | Pending invitation to join a workspace. 7-day expiry. | `workspace_invites` | id, workspace_id, email, role, invited_by_user_id, expires_at | lib/types.ts:107 |

---

## Enumerations and Constants

### Workspace Plan
| Value | Business Meaning | Usage Context |
|-------|-----------------|---------------|
| community | Free tier | workspaces.plan CHECK constraint (migration 0001) |
| cloud | Paid cloud tier | workspaces.plan |
| enterprise | Enterprise tier | workspaces.plan |

### Member Role
| Value | Business Meaning | Usage Context |
|-------|-----------------|---------------|
| viewer | Read-only access | workspace_members.role, workspace_invites.role |
| member | Standard read/write | workspace_members.role, workspace_invites.role |
| admin | Manage members + invites | workspace_members.role, workspace_invites.role |
| owner | Full workspace control | workspace_members.role |

### Member Status
| Value | Business Meaning | Usage Context |
|-------|-----------------|---------------|
| active | Active member | workspace_members.status |
| invited | Pending invitation acceptance | workspace_members.status |
| suspended | Temporarily disabled | workspace_members.status |

### ATC Layer
| Value | Business Meaning | Usage Context |
|-------|-----------------|---------------|
| UI | End-to-end browser test | atcs.layer CHECK constraint (migration 0004) |
| API | Integration/API test | atcs.layer |
| Unit | Unit test | atcs.layer |

### ATC Status
| Value | Business Meaning | Usage Context |
|-------|-----------------|---------------|
| pass | Test passed | atcs.status |
| fail | Test failed | atcs.status |
| blocked | Cannot execute (dependency) | atcs.status |
| skipped | Intentionally not run | atcs.status |
| running | Currently executing | atcs.status |
| unrun | Not yet executed | atcs.status |

### PAT Scopes
| Value | Business Meaning | Usage Context |
|-------|-----------------|---------------|
| atc:read | Read ATCs and metadata | access_tokens.scopes |
| atc:write | Create/update/delete ATCs | access_tokens.scopes |
| run:execute | Trigger test runs | access_tokens.scopes |
| workspace:admin | Manage workspace settings | access_tokens.scopes |

---

## Business Rules

### Workspace Creation
- **Description**: First-time user onboarding creates a workspace atomically via RPC
- **Entities Affected**: Workspace, WorkspaceMember
- **Validation**: User must be authenticated; slug must be unique
- **Error Message**: "Workspace slug already taken"
- **Found In**: `bunkai_bootstrap_workspace` RPC (migration 0001)
- **Given/When/Then**:
  - Given an authenticated user with no workspace
  - When they create a workspace with slug "my-team"
  - Then a workspace is created and user is assigned owner role

### Module Tree Depth
- **Description**: Module hierarchy is limited to 6 levels
- **Entities Affected**: Module
- **Validation**: CHECK constraint on path (slash-separated segments ≤ 6)
- **Error Message**: "Module tree maximum depth is 6 levels"
- **Found In**: modules table CHECK constraint (migration 0002)

### Story Deletion Prevention
- **Description**: A user story cannot be deleted if ATCs reference it
- **Entities Affected**: UserStory, ATC
- **Validation**: FK RESTRICT on atcs.user_story_id
- **Found In**: atcs table FK constraint (migration 0004)

### PAT Secret Isolation
- **Description**: Token secrets are stored in a separate table accessible only to service_role
- **Entities Affected**: AccessToken, AccessTokenSecret
- **Validation**: No grants for anon/authenticated/qa roles on secret tables
- **Found In**: migration 0011 — access_token_secrets table

### Workspace Invite Expiry
- **Description**: Invitations expire 7 days after creation
- **Entities Affected**: WorkspaceInvite
- **Validation**: expires_at = created_at + 7 days
- **Found In**: workspace_invites table (migration 0010)

### ATC Slug Uniqueness
- **Description**: ATC slugs are unique within a project
- **Entities Affected**: ATC
- **Validation**: UNIQUE(project_id, slug)
- **Found In**: atcs table (migration 0004)

---

## Entity Relationships Diagram

```mermaid
erDiagram
    Workspace ||--o{ Project : contains
    Workspace ||--o{ WorkspaceMember : has
    Workspace ||--o{ WorkspaceInvite : sends
    Workspace ||--o{ FeatureFlag : configures
    Workspace ||--o{ AccessToken : "scopes to"
    Project ||--o{ Module : organizes
    Module ||--o{ Module : "nested in"
    Module ||--o{ UserStory : groups
    UserStory ||--o{ AcceptanceCriterion : defines
    UserStory ||--o{ Atc : "tested by"
    Atc ||--o{ AtcStep : "has steps"
    Atc ||--o{ AtcAssertion : "has assertions"
    Atc }|--o{ AcceptanceCriterion : "anchors to"
    AccessToken ||--|| AccessTokenSecret : "stores hash"
```

---

## Terminology Mapping

### Technical → Business

| Technical Term | Business Term |
|---------------|---------------|
| user | Team Member |
| workspace | Organization / Team |
| project | Application Under Test |
| module | Test Folder / Test Area |
| user_story | User Story / Requirement |
| acceptance_criterion | Acceptance Criterion (AC) |
| atc | Test Case (ATC) |
| atc_step | Test Step |
| atc_assertion | Expected Result |
| access_token | Personal Access Token (PAT) |
| workspace_invite | Team Invitation |

### Abbreviations and Acronyms

| Term | Meaning |
|------|---------|
| ATC | Acceptance Test Case |
| AC | Acceptance Criterion |
| PAT | Personal Access Token |
| RLS | Row Level Security |
| RBAC | Role-Based Access Control |
| TMS | Test Management System |
| TSV | Text Search Vector (PostgreSQL full-text search) |
| RPC | Remote Procedure Call (PostgreSQL function) |

---

## Status / State Flows

### ATC Status Lifecycle
```mermaid
stateDiagram-v2
    [*] --> unrun: Created
    unrun --> running: Execute triggered
    running --> pass: All assertions pass
    running --> fail: Any assertion fails
    running --> blocked: Dependency missing
    unrun --> skipped: Manually skipped
    pass --> running: Re-execute
    fail --> running: Re-execute
    blocked --> running: Dependency resolved
    skipped --> running: Re-execute
```

### Workspace Member Lifecycle
```mermaid
stateDiagram-v2
    [*] --> invited: Invitation sent
    invited --> active: Invite accepted
    active --> suspended: Admin action
    suspended --> active: Admin reinstatement
    invited --> [*]: Invite expired (7 days)
    invited --> [*]: Invite revoked
    active --> [*]: Member removed
```

### PAT Lifecycle
```mermaid
stateDiagram-v2
    [*] --> active: Token minted
    active --> revoked: Manually revoked
    active --> [*]: Expired (if expires_at set)
    revoked --> [*]: Permanent (no unrevoke)
```

---

## UI Labels Reference

### Key Pages
| Route | Label | Purpose |
|-------|-------|---------|
| /login | Login | Magic-link authentication |
| /onboarding | Create Workspace | First-time workspace setup |
| /projects | Projects | Project listing |
| /projects/[slug] | Project Detail | ATC list, module tree |
| /projects/[slug]/atcs/[id] | ATC Editor | Step/assertion authoring |
| /workspaces/[id]/members | Members | Member management |
| /invites/accept | Accept Invite | Invite redemption |

---

## Discovery Gaps

- [ ] Jira field mapping for external_id/external_url — what Jira custom fields are used?
- [ ] Workspace plan tiers — "cloud" and "enterprise" values exist in schema but no feature gating logic found
- [ ] Activity log retention policy — no cleanup mechanism visible
- [ ] Feature flags in use — table exists but no application-level flag reads found outside schema

---

## QA Usage Guide

When writing tests for Bunkai, reference this glossary for:
1. **Entity naming**: Use the Business Name column in test case titles and descriptions
2. **State transitions**: Verify all valid transitions and block invalid ones using the state diagrams
3. **RBAC testing**: Each role (viewer/member/admin/owner) × each endpoint × each operation (CRUD)
4. **Secret isolation**: Verify qa_inspector_ro/rw cannot read secret tables
5. **Boundary values**: Module depth ≤ 6, invite expiry = 7 days, idempotency TTL = 24h
