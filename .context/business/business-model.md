# Business Model — Bunkai TMS

> Confidence: High (source code, database schema, and DESIGN.md analyzed)
> Generated: 2026-07-16

## Problem Statement

Software teams struggle to maintain living, traceable acceptance tests that bridge the gap between business requirements (user stories, acceptance criteria) and automated test execution. Traditional test management tools treat test cases as static documents disconnected from the codebase.

Bunkai solves this by providing a multi-tenant Test Management System where Acceptance Test Cases (ATCs) are first-class entities linked bidirectionally to acceptance criteria, authorable through a web UI or CLI/API, and layered by test type (UI/API/Unit). The product name "Bunkai" (分解) is the Japanese word for "analysis" or "decomposition" — reflecting the core workflow of breaking down user stories into testable components.

**Source**: README.md, DESIGN.md, app/ structure, lib/types.ts, database schema (20 tables centered on ATC authoring)

## Business Model Canvas

### Customer Segments
- **QA Engineers** — author and maintain ATCs, link to acceptance criteria, run test suites
- **Developers** — use API/CLI access with PATs for CI/CD integration
- **Engineering Managers / Tech Leads** — workspace administration, project organization
- **Source**: `workspace_members.role` (viewer/member/admin/owner), API endpoints for PAT management (CLI/CI use case)

### Value Propositions
- **Living test documentation**: ATCs linked to acceptance criteria, not orphaned spreadsheets
- **Multi-layer test authoring**: UI, API, and Unit tests in single system with consistent interface
- **API-first design**: Full OpenAPI 3.1 spec, PAT authentication for CI/CD pipelines and AI agents
- **Multi-tenancy**: Workspace isolation for teams/orgs with RBAC
- **Source**: app/atcs page (Monaco editor for step/assertion authoring), `atcs.layer` CHECK constraint, 15 OpenAPI-documented endpoints, workspace-level RLS

### Channels
- **Web application**: Next.js 15 App Router SPA at upexbunkai.vercel.app
- **REST API**: 15 endpoints at `/api/v1/` with Bearer PAT auth
- **CLI/AI Agent access**: Personal Access Tokens for programmatic integration
- **Source**: app/ route structure, `lib/api/auth.ts` dual-mode auth, `/api/v1/tokens` endpoint

### Customer Relationships
- **Self-service**: Web UI login via magic link, workspace creation, project setup
- **Automated**: API access via PATs for CI/CD and agent workflows
- **RBAC**: Four-tier role system (viewer/member/admin/owner) for team collaboration
- **Source**: app/(auth)/login/ (magic link), `workspace_members` table, `/api/v1/auth/` endpoints

### Revenue Streams
- **Unknown** — no payment integration detected. Workspace `plan` column supports values (community/cloud/enterprise) suggesting future monetization tiers.
- **Source**: `workspaces.plan` CHECK constraint with community/cloud/enterprise values; no Stripe/payment integration in codebase

### Key Resources
- **Supabase Postgres**: Database with full RLS, migrations, triggers
- **Vercel**: Hosting platform
- **Monaco Editor**: Rich text editing for ATC steps and assertions
- **Source**: supabase/migrations/, next.config.ts, components/atcs/AtcEditor.tsx

### Key Activities
- **ATC authoring**: Create/update ATCs with steps and assertions via web UI or API
- **Project organization**: Hierarchical module tree (max depth 6) for organizing test cases
- **User story mapping**: Link external issue tracker stories to ATCs
- **Workspace management**: Member invites, role assignment, PAT issuance
- **Source**: ATC editor page, `modules` table (self-referential), `user_stories.external_id`, workspace invite flow

### Key Partners
- **Supabase**: Auth (GoTrue) + Database hosting
- **Vercel**: Deployment platform
- **Resend**: Transactional email (configured, not sending in MVP)
- **Source**: package.json dependencies, `.env.example` MCP configuration, lib/supabase/ clients

### Cost Structure
- **Supabase**: Database hosting (project level)
- **Vercel**: Serverless hosting (usage-based)
- **Resend**: Email sending (pay-per-email, not yet active)
- **Source**: `.env.example` required variables, package.json production dependencies

## QA Relevance

| Business Aspect | Testing Implication |
|----------------|---------------------|
| Multi-tenancy (workspaces) | All tests need workspace context; cross-workspace isolation must be verified |
| RBAC (4 roles) | Authorization tests for each role × endpoint combination |
| Dual-mode auth (PAT + cookie) | Auth tests for both channels; PAT scoping tests |
| ATC authoring | CRUD operations on ATCs, steps, assertions; editor state management |
| Jira integration | External ID linking, sync verification |
| Full RLS | Every table access must be verified per role/permission |
| Secret isolation | Verify QA roles cannot read token hashes |

## Sources Used

| Claim | Source |
|-------|--------|
| Project name and concept | README.md, DESIGN.md |
| Tech stack | package.json, next.config.ts, tsconfig.json |
| Database schema | supabase/migrations/ (0011 files) |
| Auth flow | lib/api/auth.ts, middleware.ts, app/auth/ |
| API surface | app/api/v1/ directory, lib/openapi/registry.ts |
| Business entities | lib/types.ts, lib/types/supabase.ts |
| RBAC model | supabase/migrations RLS policies, workspace_members table |
| Workspace plan tiers | workspaces CHECK constraint migration |
| Secret isolation pattern | 0011 migration — sibling secret tables |

## Discovery Gaps

- [ ] Revenue model — plan tiers exist but no billing/payment integration
- [ ] Target market size / user personas (no user research in repo)
- [ ] Email delivery status — Resend configured but not active in MVP
- [ ] Production deployment status — need verification from team
- [ ] Competitor analysis — no market positioning documentation
