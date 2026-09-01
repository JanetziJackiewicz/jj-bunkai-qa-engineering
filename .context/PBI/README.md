# PBI — Jira Integration & QA Workspace

**Tool:** Jira Cloud (Atlassian)
**Project Key:** BK
**Project Name:** Bunkai TMS
**URL:** https://upexgalaxy69.atlassian.net/
**Access Method:** acli (CLI primary), Atlassian MCP (fallback)
**Last Updated:** 2026-07-16

---

## Backlog Location

| Attribute | Value |
|---|---|
| Jira Cloud URL | `https://upexgalaxy69.atlassian.net/browse/BK` |
| Project Key | `BK` |
| Board Type | **Unknown** — not yet verified (Scrum vs Kanban). Flagged as discovery gap. |
| Default Sync Scope | Epics + Stories + Bugs (`--types` / `JIRA_SYNC_TYPES` extendable) |

---

## Access Configuration

### Primary: acli (CLI)

```bash
# Authenticate once per machine
acli login
# Uses ATLASSIAN_URL, ATLASSIAN_EMAIL, ATLASSIAN_API_TOKEN from .env
```

- `acli` is the primary CLI for Jira operations — issue CRUD, transitions, comments, links, sprint/bulk ops.
- Full syntax + flags in `.claude/skills/acli/references/`.

### Fallback: Atlassian MCP

- OPT-IN only (documented in `docs/mcp/`). Not auto-activated.
- Used when `acli` cannot perform an operation or richer read access is needed.

### Required Environment Variables

| Variable | Purpose | Source |
|---|---|---|
| `ATLASSIAN_URL` | Atlassian site base URL | `.env` |
| `ATLASSIAN_EMAIL` | Atlassian account email | `.env` |
| `ATLASSIAN_API_TOKEN` | Atlassian API token | `.env` |

---

## Project Structure

### Issue Types

Standard Jira issue types configured in the BK project:

| Type | Sync | Coverable | Local Dir |
|---|---|---|---|
| Epic | `default` | Container | `epics/EPIC-<KEY>-<slug>/` |
| Story | `default` | Yes | `epics/.../stories/STORY-<KEY>-<slug>/` |
| Bug | `default` | Yes | `bugs/BUG-<KEY>-<slug>/` |
| Task | Unknown — not verified | — | — |
| Sub-task | Unknown — not verified | — | — |
| Defect | `discovery` | Yes | `defects/` (linked from parent) |
| Improvement | `optional` | Yes | `improvements/IMPROVEMENT-<KEY>-<slug>/` |
| Tech Story | `optional` | Yes | `tech-stories/TECHSTORY-<KEY>-<slug>/` |
| Tech Debt | `optional` | Yes | `tech-debts/TECHDEBT-<KEY>-<slug>/` |

> Task and Sub-task types are flagged as **unverified** — not yet confirmed as present in the BK project.

### Story Workflow States

Canonical workflow for Story issues (from `.agents/jira-required.yaml`):

```
Backlog → Shift-Left QA → Estimation → Ready For Dev → In Progress → In Review
                                                                          ↓
Deployed To Production ← Ready For Release ← QA Approved ← Ready For QA
                                                                          ↓
                                                      In Testing → Blocked
```

**Terminal states:** Deployed To Production (success), Aborted (cancelled).
**Defect gate:** In Testing → Blocked (when `formal_blocked_gate` is true and the `blocked` status exists).

### State Diagram

```mermaid
stateDiagram-v2
    [*] --> Backlog
    Backlog --> Shift_Left_QA: analyze
    Backlog --> Estimation: ready_to_estimate
    Shift_Left_QA --> Estimation: estimate
    Shift_Left_QA --> Backlog: back_from_shift_left_qa
    Estimation --> Ready_For_Dev: estimated_and_ready_to_work
    Estimation --> Backlog: back_from_estimation
    Ready_For_Dev --> In_Progress: start_working
    In_Progress --> In_Review: pull_request
    In_Progress --> Ready_For_QA: pushed
    In_Progress --> Ready_For_Dev: back_from_in_progress
    In_Review --> Ready_For_QA: deployed
    Ready_For_QA --> In_Testing: start_testing
    In_Testing --> QA_Approved: qa_sign_off
    In_Testing --> Ready_For_QA: back_from_in_test
    In_Testing --> Blocked: defect_reported
    QA_Approved --> Ready_For_Release: include_in_release
    QA_Approved --> In_Testing: back_from_qa_approved
    Ready_For_Release --> Deployed_To_Production: released
    Blocked --> In_Progress: fix_defect
    Blocked --> In_Testing: back_from_blocked
    Backlog --> Aborted: aborted
    Shift_Left_QA --> Aborted: aborted
    Estimation --> Aborted: aborted
    Ready_For_Dev --> Aborted: aborted
    Aborted --> Ready_For_Dev: recover
    Deployed_To_Production --> [*]
    Aborted --> [*]
```

### Bug Workflow States

```
Open → In Progress → In Review → Ready For QA → Closed
                   ↘ Deferred → In Progress (resume_fix)
Open → Cannot Reproduce | Duplicated | Rejected | Enhancement | Aborted
```

---

## Common Queries for QA (JQL)

### Current Sprint — Ready for QA

```jql
project = BK AND sprint IN openSprints() AND status = "Ready For QA" ORDER BY priority DESC
```

### Current Sprint — In Testing

```jql
project = BK AND sprint IN openSprints() AND status = "In Testing" ORDER BY updated DESC
```

### All Open Bugs

```jql
project = BK AND issuetype = Bug AND status NOT IN (Closed, Aborted, "Cannot Reproduce", Duplicated, Rejected, Enhancement) ORDER BY priority DESC, created DESC
```

### My Testing Tasks (assignee)

```jql
project = BK AND assignee = currentUser() AND status IN ("Ready For QA", "In Testing", "QA Approved", Blocked) ORDER BY updated DESC
```

### Recently Updated (last 7 days)

```jql
project = BK AND updated >= -7d ORDER BY updated DESC
```

### Stories With Open Defects

```jql
project = BK AND issuetype = Story AND issueLinkType = "is blocked by" ORDER BY priority DESC
```

---

## Integration with KATA

When `/sprint-testing` fetches a ticket, it invokes:

```bash
bun run jira:sync-issues get <KEY> --include-comments
```

This materializes Jira fields into the local PBI tree:

```
.context/PBI/
  epics/EPIC-<KEY>-<slug>/
    epic.md                       [SYNC — Jira field content]
    feature-implementation-plan.md [SYNC — Jira field / stub]
    feature-test-plan.md          [SYNC — Jira field / stub]
    stories/STORY-<KEY>-<slug>/
      story.md                    [SYNC]
      acceptance-criteria.md      [SYNC]
      acceptance-test-plan.md     [SYNC — ATP]
      acceptance-test-results.md  [SYNC — ATR]
      comments.md                 [SYNC, --include-comments]
      ...
```

**Key rules:**
- `[SYNC]` files are read-only caches — Jira is the source of truth.
- Skill-authored files (`context.md`, `test-session-memory.md`, `shift-left-refinement.md`, `test-cases/`, `evidence/`) live alongside sync files but are authored locally.
- Detailed reads (custom fields, ACs, ATP/ATR, comments) route through `bun run jira:sync-issues` — `acli view` returns null for `customfield_*`.

---

## Credentials

All credentials live in `.env` at the repo root. Never hardcode or guess.

| Variable | Purpose |
|---|---|
| `LOCAL_USER_EMAIL` | QA tester email |
| `STAGING_USER_PASSWORD` | Staging env test-user password |
| `ATLASSIAN_URL` | Atlassian site URL (`https://upexgalaxy69.atlassian.net/`) |
| `ATLASSIAN_EMAIL` | Atlassian account email |
| `ATLASSIAN_API_TOKEN` | Atlassian API token |

---

## Discovery Gaps

| # | Gap | Impact | Resolution |
|---|---|---|---|
| 1 | **Board type unknown** — Scrum vs Kanban not verified | JQL sprint queries assume Scrum; Kanban boards have no sprints, so `openSprints()` returns empty | Verify board type in Jira UI; update this README + affected JQL examples |
| 2 | **Workflow states not verified** — the story workflow (Backlog → Shift-Left QA → ... → Deployed To Production) is defined in `.agents/jira-required.yaml` but not confirmed to match the actual BK project workflow | Transitions may fail if status names don't match exactly | Run `bun run jira:sync-workflows` to pull the real workflow; reconcile diffs |
| 3 | **Custom fields not synced** — the sync populates per-field `.md` files (acceptance-criteria.md, scope.md, etc.) but the field-to-slug mapping hasn't been validated against the live BK project | Sync may produce empty stubs or miss fields entirely | Run `bun run jira:check` to audit required/optional field presence |
| 4 | **Board column mapping unknown** — which columns map to which statuses not verified | Sprint reports and WIP limits may be inaccurate | Inspect board configuration in Jira UI |
| 5 | **Task and Sub-task issue types unconfirmed** — assumed standard Jira but not verified | Tagging or issue-type filtering may miss items | Verify issue type scheme in Jira administration |
| 6 | **Xray integration status unknown** — whether the BK project has Xray Test Management enabled has not been verified | TMS modality (jira-xray vs jira-native) affects ATP/ATR artifact routing and CLI tool choice (`bun xray` vs `acli`) | Check installed apps in Jira administration; update modality decision |
