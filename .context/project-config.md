# Project Configuration

> Project: Bunkai
> Generated: 2026-07-16

## Repositories

| Repository | URL | Branch | Purpose |
|------------|-----|--------|---------|
| upex-bunkai-tms | ../upex-bunkai-tms | main | Full-stack TMS application (Next.js + Supabase) |

## Tech Stack

### Frontend
- Framework: Next.js 15 (App Router)
- Language: TypeScript 5.9+
- Styling: Tailwind CSS 3 + clsx + tailwind-merge
- State: React Context (auth-context) + Supabase realtime
- Components: shadcn/ui (Radix primitives) + Monaco Editor + TanStack Table + cmdk
- Icons: Lucide React

### Backend
- Framework: Next.js API Routes (App Router)
- Language: TypeScript 5.9+
- API Framework: Custom `withApiHandler()` wrapper with Zod validation
- OpenAPI: zod-to-openapi, served at `/api/openapi`, Scalar UI at `/api/docs`

### Database
- Type: PostgreSQL (Supabase)
- Provider: Supabase
- ORM: None (direct Supabase JS client + PostgREST)
- Schema: 20 tables, full RLS, secret isolation pattern
- Migrations: supabase/migrations/ (0011 latest)

### Infrastructure
- Cloud: Vercel (deployment)
- CI/CD: None configured yet (.github/workflows/ missing)
- Monitoring: Activity log table (in-app), stdout structured logging
- Email: Resend (configured but not sending in MVP)

## Environments

| Environment | URL | Purpose | Access |
|-------------|-----|---------|--------|
| Local | http://localhost:3000 | Dev | Direct |
| Staging | https://staging-upexbunkai.vercel.app | Pre-prod testing | Public |
| Production | https://upexbunkai.vercel.app | Live | Public |

## Tools and Access

- Issue tracker: Jira Cloud — resolved via `/acli`
- Project key: BK
- Database: Supabase MCP (resolved via `[DB_TOOL]`)
- API: OpenAPI 3.1 spec at `/api/openapi` + `bun run api:sync`
- Docs: In-repo docs/ + CONTEXT.md + DESIGN.md

## Access Checklist

- [x] Repository read access (local sibling directory)
- [x] Database access (Supabase MCP via service_role)
- [x] Issue tracker access (Jira Cloud via acli)
- [x] Staging environment reachable
- [ ] CI/CD visibility (no workflows configured)

## Discovery Gaps

- [ ] Production environment URL needs verification
- [ ] No CI/CD pipeline — GitHub Actions not configured
- [ ] Email sending (Resend) — configured but email dispatch not active in MVP
- [ ] Frontend repo path in project.yaml has typo (`upex-buncai-tms` vs actual `upex-bunkai-tms`) — same monorepo
