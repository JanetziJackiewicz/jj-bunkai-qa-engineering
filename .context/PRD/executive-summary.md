# Executive Summary — Bunkai TMS

> Generated: 2026-07-16
> Confidence: High (source code, database schema, DESIGN.md, and business-model.md analyzed)
> Sources: target repo `upex-bunkai-tms`, QA repo `.context/business/*`, risk assessment

---

## 1. Problem Statement

Software teams manage acceptance tests as disconnected artifacts — spreadsheets, wiki pages, or static documents that drift from the codebase the moment they are written. Test cases lack bidirectional links to the acceptance criteria they verify, making it impossible to answer "which tests cover which requirements" without manual archaeology. **Source**: business-model.md:8-10

Traditional test management tools compound this problem by treating tests as passive documentation rather than living entities. Teams cannot author tests through a code-friendly workflow (CLI/API), cannot classify tests by layer (UI, API, Unit) in a unified system, and cannot scope test visibility across multiple teams or projects without workspace-level isolation. CI/CD pipelines and AI agents — the primary consumers of automated test specifications — are forced to parse non-machine-readable formats or rely on brittle scrapers. **Source**: business-model.md:24-27, lib/api/auth.ts:7-10

Bunkai TMS addresses these gaps by making Acceptance Test Cases (ATCs) first-class, versioned, and API-accessible entities — anchored to user stories and acceptance criteria in a single multi-tenant system. The product name "分解" (Bunkai), Japanese for "analysis" or "decomposition," captures the core workflow: breaking down product requirements into testable, traceable components. **Source**: DESIGN.md:11, business-model.md:10

---

## 2. Solution Overview

### Product Vision

**Bunkai is a multi-tenant Test Management System where acceptance test cases are living, API-addressable entities — authorable through a web UI or CLI, layered by test type, and bidirectionally linked to acceptance criteria — so teams never lose traceability between requirements and verification.**

### Core Capabilities

| Capability | Description | Evidence |
|---|---|---|
| Multi-tenant workspaces | Per-team boundaries with slug-based identity, RBAC (viewer/member/admin/owner), and plan tiers | `workspaces` table (0001_tenancy.sql:27), `workspace_members.role` CHECK constraint (lib/types.ts:13) |
| Hierarchical project organization | Module tree with self-referential nesting, max depth 6, project-scoped ATCs | `modules` table with `parent_module_id` (lib/types.ts:42-50), CHECK constraint on path depth (domain-glossary.md:198-203) |
| ATC authoring (Monaco editor) | Rich test authoring with steps, assertions, input data, expected outcomes, layer classification (UI/API/Unit), full-text search via PostgreSQL tsvector | `atcs` table (lib/types.ts:74-87), `atc_steps` + `atc_assertions` tables (lib/types.ts:89-103), ATC Status lifecycle (domain-glossary.md:288-301) |
| User story ↔ ATC bidirectional linking | External issue tracker integration via `external_id`/`external_url`, M:N ATC↔AC linkage, RESTRICT delete prevents orphaned ATCs | `user_stories.external_id` (lib/types.ts:57-58), `atc_acceptance_criteria` join table (lib/types.ts:105-108), FK RESTRICT (domain-glossary.md:205-209) |
| Dual-mode API access | Bearer PAT for CLI/CI agents (scoped: `atc:read`, `atc:write`, `run:execute`, `workspace:admin`), Supabase cookie for browser sessions; both supported simultaneously | `requireAuth()` dual check (lib/api/auth.ts:20-49), PAT scopes (domain-glossary.md:176-181) |
| Headless authentication | Magic-link email signin/signup with PAT minting via API; invite flow with 7-day expiry, token secret isolation in sibling tables | `/api/v1/auth/signin`, `/api/v1/auth/signup` (app/api/v1/auth/), `access_token_secrets` table (0011_split_token_secrets.sql), invite expiry (domain-glossary.md:217-222) |
| OpenAPI 3.1 specification | 15 documented endpoints at `/api/opendocs`, Scalar UI at `/api/docs`, type-safe generated schemas | `route.openapi.ts` files (14 endpoint pairs), `/api/v1/` directory |
| Secret isolation | Token hashes stored in sibling tables with no grants for non-service roles; qa_inspector_ro/rw cannot read secrets | migration 0011 (risk-assessment.md:22-28), domain-glossary.md:211-216 |
| Full-text search | PostgreSQL tsvector on ATC titles/descriptions with weighted ranking | `atcs.tsv` column (lib/types.ts:76) |
| Dark-first design system | Vermillion accent (#d9543f), JetBrains Mono + Inter, 4px grid, WCAG AA contrast verified | DESIGN.md:18-24, DESIGN.md:28-83 |

### Key Differentiators

| Differentiator | How Bunkai Differs | Evidence |
|---|---|---|
| API-first architecture | Full OpenAPI spec + PAT auth designed for CI/CD and AI agent consumption from day one — not retrofitted | 15 endpoint OpenAPI files, `requireBearerToken()` middleware, PAT scoping (lib/api/auth.ts:53-59) |
| Layer-classified tests | ATCs carry a `layer` tag (UI/API/Unit) — enables filtering, reporting, and execution routing by test type in a single system | `atcs.layer` CHECK constraint with UI/API/Unit (lib/types.ts:71) |
| Living traceability | ATCs are not detached documents; they link to the user story and acceptance criteria they verify, with delete protection | FK RESTRICT on `atcs.user_story_id` (domain-glossary.md:205-209) |
| Secret-first security posture | PAT hashes isolated in sibling tables, RLS on every table, QA inspector roles explicitly excluded from secret access | migration 0011 (risk-assessment.md:22-28), RLS policies in every migration |

---

## 3. Success Metrics

### Tracked Metrics (from codebase)

| Metric | Where Measured | Evidence |
|---|---|---|
| ATC count per project | Queryable via `atcs` table grouped by `project_id` | lib/types.ts:74-87 (`atcs` table schema) |
| ATC status distribution | `atcs.status` column: pass/fail/blocked/skipped/running/unrun | lib/types.ts:72 |
| ATC layer distribution | `atcs.layer` column: UI/API/Unit | lib/types.ts:71 |
| Workspace member count | `workspace_members` table per workspace | lib/types.ts:25-31 |
| PAT issuance count | `access_tokens` table, revocable/expirable | lib/types.ts:84 (access_tokens schema) |
| Invite conversion rate | `workspace_invites` status → `workspace_members.status` transition | domain-glossary.md:303-313 |

### Inferred KPIs (deduced from feature set)

| KPI | Rationale | Evidence |
|---|---|---|
| Time-to-first-ATC | Onboarding RPC (`bunkai_bootstrap_workspace`) + workspace creation + first ATC authoring flow | bootstrap RPC (migration 0006), workspace creation rule (domain-glossary.md:187-196) |
| ATC authoring velocity | Monaco editor + steps/assertions input speed; CLI/API path for programmatic creation | ATC editor page (README.md route /projects/[slug]/atcs/[id]) |
| Test execution pass rate | `atcs.status` distribution across workspace → project → module hierarchy | ATC status lifecycle (domain-glossary.md:288-301) |

### Unknown Metrics (not measurable from code alone)

| Gap | Why Unknown |
|---|---|
| Daily/Monthly Active Users | No analytics instrumentation detected in codebase |
| Workspace retention / churn | No user-tracking or session analytics |
| Revenue / conversion rate | No payment integration; plan tiers exist in schema but no billing code (business-model.md:42-43) |
| API call volume per PAT | No request-count tracking on token usage |
| Search latency / tsvector performance | No performance monitoring instrumentation |

---

## 4. Target Users

| Persona | System Role | Core Need | Evidence |
|---|---|---|---|
| **QA Engineer** | `member` or `admin` in workspace | Author, organize, and maintain ATCs linked to user stories; run test suites; classify tests by layer | `atcs.layer` (UI/API/Unit), Monaco editor for step/assertion authoring, `atc_steps.input_data` + `expected` fields (lib/types.ts:48-55, 89-96) |
| **Developer** | `member` in workspace; PAT holder | Integrate test execution into CI/CD pipelines; query ATCs programmatically via API; link ATCs to Jira stories | PAT scopes (atc:read/atc:write/run:execute), `external_id`/`external_url` on user_stories (lib/types.ts:57-58), 15 API endpoints |
| **Engineering Manager / Tech Lead** | `admin` or `owner` in workspace | Manage workspace members, invite team members, assign roles, organize project hierarchy, view test coverage across projects | `workspace_members.role` (owner/admin), invite flow with 7-day expiry (domain-glossary.md:217-222), `modules` tree with max depth 6 (domain-glossary.md:198-203) |
| **CI/CD Agent / AI Agent** | PAT holder (no browser session) | Headless API access for automated test execution, ATC synchronization, result reporting | Bearer auth path in `requireAuth()` (lib/api/auth.ts:21-31), `/api/v1/auth/signup` returns PAT for headless signup |

---

## 5. Product Scope

### Included (MVP — implemented in codebase)

- Multi-tenant workspace creation with RBAC (viewer/member/admin/owner)
- Project and hierarchical module tree (max depth 6)
- ATC CRUD with steps, assertions, layer classification, status tracking, and versioning
- User story and acceptance criteria management with external Jira linking
- Dual-mode authentication (cookie + Bearer PAT) with scope gating
- Workspace member invitation with 7-day expiry
- PAT lifecycle management (mint, list, revoke, expire)
- Full-text search on ATCs via PostgreSQL tsvector
- OpenAPI 3.1 specification with Scalar documentation UI
- Full RLS on every table
- Idempotency key protection on POST endpoints (24h TTL)
- Activity log (audit-light)
- Feature flags infrastructure (no application-level reads detected yet)
- User view state persistence
- Dark theme design system (vermillion accent, JetBrains Mono + Inter)

**Source**: business-model.md:51-56, domain-glossary.md (all entity sections), CLAUDE.md:148-197 (skill registry), supabase/migrations/ (12 files covering 20 tables)

### Not Included (explicitly absent from codebase)

- Payment/billing integration
- Email sending (Resend configured but not sending in MVP)
- Light theme (Phase 2 per DESIGN.md:22)
- CI/CD pipeline (no GitHub Actions workflows)
- Automated test execution engine
- Mind-map view (Phase 2 per DESIGN.md:193)
- Test run scheduling / cron triggers
- Report generation / analytics dashboard
- SSO / OAuth integration
- Import/export from other TMS tools

**Source**: business-model.md:96-101 (Discovery Gaps), risk-assessment.md:6-10 (zero test coverage), risk-assessment.md:30-35 (email not active), DESIGN.md:166 (light theme Phase 2), DESIGN.md:193 (mind-map Phase 2)

### Future Indicators (present in schema but not yet active)

| Indicator | Source |
|---|---|
| Workspace plan tiers (community/cloud/enterprise) — suggests monetization roadmap | `workspaces.plan` CHECK constraint (lib/types.ts:12) |
| Feature flags table — suggests gradual rollout / A/B testing plans | `feature_flags` table (0009_cross_cutting.sql) |
| User view state persistence — suggests personalized UI preferences coming | `user_view_state` table (0009_cross_cutting.sql) |
| Magic-link token audit trail — suggests email delivery hardening planned | `magic_link_tokens` table (0009_cross_cutting.sql) |

---

## 6. Discovery Gaps

| # | Gap | Impact | Mitigation |
|---|---|---|---|
| 1 | Revenue model undefined — plan tiers exist but no billing/payment integration | Cannot validate business viability or test pricing flows | Treat `plan` as a label only; monitor for billing code additions (business-model.md:42-43) |
| 2 | No CI/CD pipeline — zero GitHub Actions workflows | Every deployment is a blind push; no automated quality gates | QA repo will configure CI; blocked until target repo accepts workflow PR (risk-assessment.md:14-20) |
| 3 | Zero test coverage — no test files, frameworks, or scripts in target repo | 15 endpoints, 20 tables, RBAC, and RLS have zero automated verification | This QA repo provides the full test framework; critical-path tests are first priority (risk-assessment.md:6-13) |
| 4 | Email delivery inactive — Resend configured but not sending | Cannot test end-to-end invite or magic-link flows through real email | Mock Resend in tests; add real-email tests when sending goes live (risk-assessment.md:30-35) |
| 5 | Jira custom-field mapping unknown — `external_id`/`external_url` columns exist but the Jira field IDs are not documented | Cannot validate sync correctness or write integration tests against real Jira | Load `.agents/jira-fields.json` when Jira integration testing begins (domain-glossary.md:343) |
| 6 | Feature flags unused at application level — table exists but no code reads flags | Cannot test gradual rollout or feature-gating behavior | Flag table is infrastructure-only; no user-facing behavior to test yet (domain-glossary.md:346) |
| 7 | No analytics or usage tracking | Cannot measure DAU, retention, or feature adoption | Note as constraint; revisit if analytics are added (business-model.md:99) |
| 8 | QA database role grants unverified — secret isolation depends on Supabase dashboard config | If misconfigured, QA roles could read token hashes | Verify in Supabase dashboard; add DB-level test for secret-table access (risk-assessment.md:22-28) |
| 9 | Production deployment status unverified | Cannot confirm the app is live and serving users | Verify with team; target `upexbunkai.vercel.app` per `.agents/project.yaml:9` |

---

## 7. QA Relevance

### Critical Testing Areas (highest risk × highest business value)

| Area | What to Test | Why It Matters |
|---|---|---|
| **Authentication (dual-mode)** | Bearer PAT + cookie session: token minting, revocation, expiry, scope gating, simultaneous use | Auth is the gate to every endpoint; dual-mode complexity doubles the attack surface (lib/api/auth.ts:7-10) |
| **Role-Based Access Control** | 4 roles × 15 endpoints × 3 operations (CRUD) = ~180 authorization test combinations | Incorrect RBAC means data leaks across workspaces or privilege escalation (business-model.md:75) |
| **Multi-tenancy isolation** | Cross-workspace data leakage: can a member of workspace A read workspace B's projects, ATCs, or members? | RLS is the only tenant boundary; a single misconfigured policy breaks isolation for all tenants (business-model.md:74) |
| **Secret isolation** | Confirm `qa_inspector_ro`/`qa_inspector_rw` cannot read `access_token_secrets` or `magic_link_tokens` | Exposure of PAT hashes compromises all API access; exposure of magic-link tokens compromises all auth (risk-assessment.md:22-28) |
| **ATC authoring core flow** | Create → update → classify → search → delete (with steps, assertions, AC links) | ATC authoring is the product's core value proposition (business-model.md:24) |
| **API contract (OpenAPI)** | Every endpoint matches its OpenAPI 3.1 spec: request/response shapes, status codes, error envelopes | API is the primary interface for CI/CD and AI agents; spec drift breaks all integrations (business-model.md:26) |

### Risk Areas (test early, test often)

| Risk | Severity | Test Strategy |
|---|---|---|
| Story deletion with linked ATCs | HIGH | Verify FK RESTRICT blocks deletion; test error message; test that unlinking ATCs then allows deletion (domain-glossary.md:205-209) |
| Module tree depth overflow | MEDIUM | Test boundary: create module at depth 6 succeeds; depth 7 fails with clear error; test path-bypass attempts (domain-glossary.md:198-203) |
| Invite expiry window | MEDIUM | Test: invite at t=0, accept at t=6d succeeds; accept at t=8d fails; test time-zone edge cases (domain-glossary.md:217-222) |
| PAT revocation timing | MEDIUM | Test: revoke PAT, immediate subsequent request returns 401; test revoked PAT does not affect cookie sessions (lib/api/auth.ts:20-31) |
| Idempotency key replay | MEDIUM | Test: POST with same key twice returns same result; key reuse after 24h TTL creates new resource (0009_cross_cutting.sql) |
| Workspace slug collision | LOW | Test: UNIQUE constraint on slug; case-sensitivity; slug normalization on creation (0001_tenancy.sql) |
| ATC slug uniqueness per project | LOW | Test: duplicate slug within same project fails; same slug in different projects succeeds (domain-glossary.md:223-227) |

---

## 8. Document References

| Document | Path | Role |
|---|---|---|
| Business Model | `.context/business/business-model.md` | Problem statement, value props, customer segments, revenue model |
| Domain Glossary | `.context/business/domain-glossary.md` | Entity definitions, state machines, business rules, terminology mapping |
| Risk Assessment | `.context/risk-assessment.md` | Top 4 risks with severity, impact, and mitigation |
| Project Config | `.agents/project.yaml` | Environment URLs, stack declarations, testing defaults |
| CLAUDE.md (QA repo) | `CLAUDE.md` | Skill registry, workflow pipeline, AI behavior rules |
| CLAUDE.md (target) | `../upex-bunkai-tms/CLAUDE.md` | Target app architecture, conventions, workflow |
| DESIGN.md (target) | `../upex-bunkai-tms/DESIGN.md` | Brand identity, design system tokens, component vocabulary |
| README.md (target) | `../upex-bunkai-tms/README.md` | Prerequisites, tech stack, setup guide |
| Entity Types | `../upex-bunkai-tms/lib/types.ts` | All TypeScript interfaces for business entities |
| API Auth | `../upex-bunkai-tms/lib/api/auth.ts` | Dual-mode auth implementation (cookie + Bearer PAT) |
| DB Migrations | `../upex-bunkai-tms/supabase/migrations/` | 12 migrations defining 20 tables, RLS policies, triggers, RPCs |
| API Routes | `../upex-bunkai-tms/app/api/v1/` | 15 REST endpoints with paired OpenAPI specs |
| PRD Index | `.context/PRD/README.md` | PRD folder purpose and generation instructions |
