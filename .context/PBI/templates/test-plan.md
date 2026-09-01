# Acceptance Test Plan (ATP) Template

> Format-reference guide. Per-ticket content is authored by `/sprint-testing` and pushed to Jira (custom field or Xray Test Plan), then synced back as `acceptance-test-plan.md`. This template defines the expected shape, not a per-story authoring target.

---

## Header

| Field | Value |
|---|---|
| **Story Key** | `BK-XXX` |
| **Story Title** | [Feature summary] |
| **Sprint** | `Sprint N` / `Backlog` |
| **QA Engineer** | [name] |
| **Plan Date** | YYYY-MM-DD |

---

## AC → TC Mapping

Each acceptance criterion maps to one or more test cases.

| AC | AC Summary | Covered By | Coverage |
|---|---|---|---|
| AC1 | [Given/When/Then summary] | TC-001, TC-002 | Full |
| AC2 | [Given/When/Then summary] | TC-003 | Full |
| AC3 | [Given/When/Then summary] | TC-004, TC-005 (edge) | Full + Edge |

---

## In-Scope

```
- [What we ARE testing — tied to ACs]
- [Core user flows]
- [Critical paths]
```

## Out-of-Scope

```
- [What we are NOT testing — explicit exclusions]
- [Flows covered by other stories]
- [Third-party services assumed working]
- [Performance / load testing (unless AC requires it)]
```

---

## Test Types

| Type | Included | Rationale |
|---|---|---|
| **Functional** | Yes / No | [Core behavior verification] |
| **UI / Visual** | Yes / No | [Layout, responsiveness, states] |
| **API / Contract** | Yes / No | [Endpoint input/output, error codes] |
| **Database** | Yes / No | [Data integrity, constraints, migrations] |
| **Performance** | Yes / No | [Response times, rendering thresholds] |
| **Security** | Yes / No | [Auth, RBAC, input validation, tokens] |
| **Accessibility** | Yes / No | [Keyboard nav, screen reader, ARIA] |

---

## Test Environments

| Environment | URL | Purpose |
|---|---|---|
| Staging | `{{environments.staging.web_url}}` | Primary QA environment |
| Local | `{{environments.local.web_url}}` | Dev-loop / debugging |
| Production | _env-dependent_ | Smoke only (post-deploy); add `environments.production.web_url` if the project defines a production env |

---

## Test Data Requirements

```
- [Seed data: users, tenants, projects, etc.]
- [Pre-existing state: e.g. "tenant with 3 active projects and 1 archived"]
- [Data isolation: self-contained test tenant vs shared staging data]
```

---

## Test Cases

### TC-001 — [Title]

| Field | Value |
|---|---|
| **Priority** | Critical / High / Medium / Low |
| **Type** | Functional / UI / API / DB / Security / A11y |
| **AC Reference** | AC1 |
| **Automatable** | Yes / No |
| **Preconditions** | [Setup required before test] |
| **Steps** | 1. [Action] 2. [Action] 3. [Action] |
| **Expected Result** | [Observable outcome] |

### TC-002 — [Title]

| Field | Value |
|---|---|
| **Priority** | ... |
| **Type** | ... |
| **AC Reference** | ... |
| **Automatable** | ... |
| **Preconditions** | ... |
| **Steps** | ... |
| **Expected Result** | ... |

---

## Edge Cases & Negative Tests

| # | Scenario | Expected Behavior |
|---|---|---|
| E1 | [e.g. empty input, 5000-char input, special characters] | [How the system should handle it] |
| E2 | [e.g. concurrent edits, rapid double-click] | [Idempotency or conflict behavior] |
| E3 | [e.g. expired session mid-flow] | [Graceful redirect to login] |
| N1 | [e.g. unauthorized role tries to access] | [403 or redirect] |
| N2 | [e.g. invalid UUID in URL param] | [400 or 404, not 500] |

---

## Dependencies / Blockers

```
- [Dependency: e.g. BK-50 must be merged before testing]
- [Blocker: e.g. staging DB migration pending]
- [External: e.g. Resend API key not configured for staging env]
```

---

## Execution Checklist

- [ ] Test data seeded / verified
- [ ] Environment confirmed (correct build deployed)
- [ ] All preconditions met
- [ ] TC-001 executed — [PASS / FAIL]
- [ ] TC-002 executed — [PASS / FAIL]
- [ ] ...
- [ ] Edge cases explored (E1–EN)
- [ ] Negative tests run (N1–NN)
- [ ] Trifuerza loop completed (UI → API → DB cross-check)
- [ ] Evidence captured (screenshots, traces, logs)
- [ ] Bugs filed for all FAIL results (linked via `Problem/Incident` or `Blocks`)

### Sign-Off

| Role | Name | Date | Verdict |
|---|---|---|---|
| QA Engineer | [name] | YYYY-MM-DD | PASS / FAIL / BLOCKED |

---

## Discovery Gaps

| # | Gap | Impact |
|---|---|---|
| 1 | No standard AC→TC mapping tool — mapping is manual in ATP authoring | Traceability gaps possible if ACs change after ATP is written |
| 2 | Test type coverage defaults (Performance, Security, A11y) are per-story judgment calls — no org-wide policy defined | Inconsistent coverage across stories |
| 3 | Edge case catalog is project-specific — no shared edge-case library for Bunkai TMS (tenant isolation boundary, multi-tenant data leak scenarios, token expiry mid-operation) | QA engineers must rediscover domain-specific edge cases per story |
| 4 | Test data isolation strategy not formalized — staging DB may be shared across QA sessions | Test data contamination risk; parallel QA on different stories may interfere |
| 5 | No automated evidence-capture pipeline in CI — screenshots/traces are manual | Evidence may be missing for FAIL results without explicit checklist discipline |
