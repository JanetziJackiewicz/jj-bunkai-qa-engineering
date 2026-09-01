# User Story Template

> Format-reference guide. Per-ticket content is synced from Jira via `/sprint-testing` — this template defines the expected shape, not a per-story authoring target.

---

## Story Header

```
[KEY] — [TITLE]

As a [PERSONA]
I want to [ACTION]
So that [BENEFIT]
```

**Placeholders:**

| Placeholder | Meaning | Example |
|---|---|---|
| `[KEY]` | Jira issue key | `BK-42` |
| `[TITLE]` | Short, descriptive title | `Filter projects by status` |
| `[PERSONA]` | End-user role | `project manager` |
| `[ACTION]` | What the user does | `filter the project list by status` |
| `[BENEFIT]` | Business value delivered | `I can focus on active projects` |

---

## Acceptance Criteria

Each AC follows Given/When/Then format and is independently testable.

```
AC1 — [Short label]
  Given [precondition / initial state]
  When [action / trigger]
  Then [observable outcome]

AC2 — [Short label]
  Given [precondition / initial state]
  When [action / trigger]
  Then [observable outcome]

...
```

**AC Checklist:**

- [ ] **Specific** — no ambiguity about what "works" means
- [ ] **Testable** — can be verified by a human or automated test
- [ ] **Independent** — each AC stands alone (no "same as AC1" cross-references)
- [ ] **Business-focused** — describes user-visible behavior, not internal implementation

---

## Technical Notes

Checklist for Dev-provided implementation context:

- [ ] Affected routes / endpoints
- [ ] Affected database tables / migrations
- [ ] Affected UI components
- [ ] New or changed environment variables
- [ ] Third-party service dependencies
- [ ] Feature flags or rollout config
- [ ] Breaking changes (API contracts, DB schema, UI flows)

---

## Out of Scope

Explicit exclusions — what this story is NOT expected to deliver:

```
- [Exclusion 1: e.g. does not include bulk-edit across multiple projects]
- [Exclusion 2: e.g. does not support custom statuses — uses system defaults only]
- ...
```

---

## Discovery Gaps

| # | Gap | Impact |
|---|---|---|
| 1 | Persona definitions for Bunkai TMS not yet documented (project manager, QA engineer, developer, admin, tenant owner?) | ACs may reference roles that lack a shared glossary |
| 2 | Given/When/Then enforcement level unknown — some teams use Gherkin (`.feature` files), others use plain-text ACs | Automation binding strategy (BDD vs procedural) depends on this |
| 3 | No AC template for non-functional requirements (performance thresholds, concurrency limits, accessibility targets) | NFRs may be overlooked in QA planning |
| 4 | Mockup/design reference convention not standardized — some stories embed Figma links, others use attached images | QA visual verification strategy varies per story |
