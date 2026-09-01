# Non-Functional Specifications — Bunkai TMS

> Source: code audit of `upex-bunkai-tms` (Next.js 15 + Supabase + Vercel).
> Discovery date: 2026-07-16.
> Each NFR traces to a source file with line-level evidence.

---

## 1. NFR Summary

| Category | ID Range | Implemented | Partially | Gap | Notes |
|----------|----------|:-----------:|:---------:|:---:|-------|
| Performance | NFR-PERF-001..004 | 1 | 1 | 2 | No rate limiting; no caching layer |
| Security | NFR-SEC-001..007 | 5 | 1 | 1 | CSP headers missing; otherwise strong |
| Reliability | NFR-REL-001..005 | 3 | 0 | 2 | No retry/circuit-breaker |
| Scalability | NFR-SCALE-001..004 | 2 | 0 | 2 | Stateless app is a good start |
| Observability | NFR-OBS-001..005 | 2 | 0 | 3 | No APM, metrics, or alerting |
| Compliance | — | 0 | 0 | 2 | GDPR & SOC2 — Needs Review |

**Overall maturity**: foundational security + error handling in place. Gaps cluster in operational readiness (rate limiting, caching, monitoring, alerting, retry strategies).

---

## 2. Performance

### NFR-PERF-001: API Response Time Budget

| Aspect | Value |
|--------|-------|
| Target | p95 < 500ms, p99 < 1000ms for read-heavy endpoints; < 2000ms for mutation endpoints (inferred — no SLO defined) |
| Implementation | No explicit timeout or budget enforced. Supabase round-trip dominates latency. No `AbortSignal` timeout wiring found. |
| Evidence | `lib/api/handler.ts:27-61` — `withApiHandler` wraps every route but does not enforce a time budget. |

The application relies on Vercel's 10-second function timeout (Hobby/Pro plan) as the sole hard deadline. There is no application-level request deadline, no `Promise.race` with a timeout, and no budget-tracking middleware.

**QA-relevant**: load-test GET/POST endpoints with Artillery or k6; measure p95/p99 under concurrency. Establish baseline before adding timeouts.

---

### NFR-PERF-002: Rate Limiting

| Aspect | Value |
|--------|-------|
| Target | Per-user: 100 req/min (inferred). Per-IP: 60 req/min for unauthenticated endpoints (inferred). |
| Implementation | **GAP** — no rate-limiting middleware found anywhere in the codebase. |
| Evidence | `lib/api/error-envelope.ts:27` — `RATE_LIMITED` error code is defined (`rate_limited` → 429) but never referenced by any middleware. `next.config.ts:4-11` — no `headers()` export for edge-level rate limiting. No `@vercel/edge-rate-limiter`, `upstash-ratelimit`, or similar dependency in `package.json`. |

The error envelope has a `rate_limited` code slot ready for use, which suggests rate limiting was planned but not yet wired. Vercel's edge network provides DDoS protection at the platform level, but application-layer rate limiting (per-user, per-endpoint) is absent.

**QA-relevant**: test that a `429` code path exists by wiring a lightweight in-memory limiter (e.g., `Map` with sliding window) for dev verification, then test that the `rate_limited` envelope shape matches the error contract.

---

### NFR-PERF-003: Database Query Optimization

| Aspect | Value |
|--------|-------|
| Target | Full-text search queries < 100ms (inferred) |
| Implementation | PostgreSQL GIN index on `atcs.tsv` for full-text search. B-tree indexes on all foreign-key columns. `token_prefix` index for O(1) PAT lookup. |
| Evidence | `supabase/migrations/0004_atcs.sql:74` — `create index if not exists atcs_tsv_gin_idx on public.atcs using gin (tsv);` `supabase/migrations/0004_atcs.sql:35-47` — `bunkai_atcs_refresh_tsv()` trigger maintains `tsv` column from `title` + `tags`. `supabase/migrations/0008_access_tokens.sql:39` — `access_tokens_token_prefix_idx`. |

The GIN-backed tsvector column is the only performance-oriented DB index beyond standard FK indexes. No `pg_stat_statements` monitoring, no `EXPLAIN ANALYZE` guardrails, no query-time budget.

**QA-relevant**: seed 10k+ ATCs with varied tags, benchmark `to_tsquery` searches via the API, verify GIN index is used (`EXPLAIN` in Supabase SQL editor).

---

### NFR-PERF-004: Caching Strategy

| Aspect | Value |
|--------|-------|
| Target | Static assets: 5 min (achieved). Dynamic data: none (gap). |
| Implementation | `force-static` + `cache-control: public, max-age=300` on the OpenAPI spec endpoint. No Redis, no in-memory cache, no ISR, no `stale-while-revalidate`. |
| Evidence | `app/api/openapi/route.ts:14` — `export const dynamic = 'force-static';` `app/api/openapi/route.ts:23` — `'cache-control': 'public, max-age=300, s-maxage=300'`. |

No caching layer exists for dynamic API responses. No `ioredis`, `redis`, `upstash`, or `lru-cache` dependencies. The app depends entirely on Vercel's Edge CDN for static assets and Supabase's internal buffer cache for repeated queries.

**QA-relevant**: verify `GET /api/openapi` returns `Cache-Control: public, max-age=300` header. Benchmark repeated reads of the same ATC/project list to quantify the absence of cache (baseline for future Redis/ISR work).

---

## 3. Security

### NFR-SEC-001: Authentication

| Aspect | Value |
|--------|-------|
| Target | Dual-mode: cookie-based (browser) + Bearer PAT (CLI/agent). All failures collapse to uniform 401. |
| Implementation | `requireAuth()` checks `Authorization: Bearer bk_pat_*` first, falls back to Supabase session cookie via `getUser()`. Bearer path: prefix-indexed lookup → SHA-256 constant-time hash compare → scope + expiry + revocation checks. |
| Evidence | `lib/api/auth.ts:20-49` — dual-mode dispatch. `lib/api/middleware/bearer.ts:28-113` — full Bearer verify pipeline. `middleware.ts:19-55` — Next.js middleware for page-protection (cookie-only, no Bearer). |

The Bearer layer (`lib/api/middleware/bearer.ts`) uses service_role to bypass RLS for the hash-verify step, which is safe because the hash lives in a sibling table (`access_token_secrets`) that has no grants for anon/authenticated/qa roles.

**QA-relevant**: test all auth failure modes return identical 401 shape (no info leak). Test Bearer + cookie coexistence (cookie + Bearer → Bearer wins). Test PAT expiry, revocation, scope enforcement.

---

### NFR-SEC-002: Authorization (RBAC)

| Aspect | Value |
|--------|-------|
| Target | 4 roles: viewer, member, admin, owner. Full RLS on every table. |
| Implementation | Role stored in `workspace_members.role`. RLS policies resolve workspace membership via EXISTS subquery on `workspace_members`. Mutations require `role IN ('member','admin','owner')`; SELECT requires `status = 'active'`. |
| Evidence | `supabase/migrations/0001_tenancy.sql:44` — role CHECK constraint. `supabase/migrations/0004_atcs.sql:92-173` — full RLS policy set for atcs table (representative of all tables). `lib/api/auth.ts:53-59` — `requireScopeOrCookie()` gates Bearer scopes at the API layer. |

Every table in the schema has RLS enabled with policies gated on `workspace_members` membership. Browser sessions (cookie) bypass scope checks (the UI gates what the user sees); Bearer tokens must carry explicit scopes.

Bugs to watch: RLS EXIST-subqueries on workspace_members can be expensive without careful indexing (mitigated by `workspace_members_user_id_idx`).

**QA-relevant**: test cross-workspace isolation (user in workspace A cannot read workspace B data). Test role escalation (viewer cannot POST; member can). Test Bearer token with missing scope returns 403.

---

### NFR-SEC-003: HTTP Security Headers & CSP

| Aspect | Value |
|--------|-------|
| Target | CSP, HSTS, X-Content-Type-Options, X-Frame-Options, Referrer-Policy (inferred — standard baseline) |
| Implementation | **GAP** — no security headers configured. No `headers()` export in `next.config.ts`. No Helmet middleware. |
| Evidence | `next.config.ts:4-11` — only `reactStrictMode`, `outputFileTracingRoot`, `typedRoutes`, `images.remotePatterns`. Zero security-related config. |

The app inherits whatever defaults Vercel + Next.js provide, which do not include CSP, HSTS, or frame protection headers. The `x-request-id` header is propagated (`lib/api/request-id.ts`) but no other security headers are set.

**QA-relevant**: run OWASP ZAP or Mozilla Observatory against the deployed app. Document missing headers. A `next.config.ts` `headers()` export is the remediation path — test headers appear on every route after adding them.

---

### NFR-SEC-004: Input Validation

| Aspect | Value |
|--------|-------|
| Target | All API inputs validated before touching DB or business logic. |
| Implementation | Zod schemas on every route handler input. `withApiHandler` catches `ZodError` and maps it to `validation_failed` (422) with structured `details`. |
| Evidence | `lib/api/handler.ts:64-77` — `toApiError()` catches `ZodError` → `ApiError('validation_failed', ...)`. `lib/api/error-envelope.ts:18` — `VALIDATION_FAILED` code → 422. Route-level schemas (not shown here — present in every `app/api/v1/*/route.ts` file). |

The `withApiHandler` wrapper provides a single universal validation gate. Routes parse their input with Zod, and any `ZodError` thrown during handler execution is caught and mapped. No raw `request.body` reaches business logic.

**QA-relevant**: fuzz every endpoint with invalid payloads. Verify 422 shape includes `details` array with field-level errors. Verify no 500 on malformed JSON (should be 422).

---

### NFR-SEC-005: Data Protection & Secret Isolation

| Aspect | Value |
|--------|-------|
| Target | No secret material exposed to non-service_role DB roles. Token hashes never in queryable tables for QA/analytics roles. |
| Implementation | Secret hashes moved from main tables to 1:1 sibling tables (`access_token_secrets`, `magic_link_token_secrets`, `workspace_invite_secrets`). REVOKE ALL from anon, authenticated, qa_inspector_ro, qa_inspector_rw. Only service_role has grants. |
| Evidence | `supabase/migrations/0011_split_token_secrets.sql:20-35` — `access_token_secrets` table with `revoke all ... from anon, authenticated, qa_inspector_ro, qa_inspector_rw; grant select, insert, update, delete ... to service_role;`. `lib/api/pat.ts:66-72` — PAT mint writes hash to `access_token_secrets` via admin client. |

This is an elegant defense-in-depth pattern: even if a QA read-only role is compromised, it cannot read the hash needed to forge or verify tokens. The `service_role` key is server-only (`lib/supabase/admin.ts:5` — `import 'server-only'`), validated at startup (`lib/env.ts`), and never exposed to the browser bundle.

No hardcoded secrets found in source code. Environment variables validated via Zod at import time.

**QA-relevant**: verify `access_token_secrets` table is not accessible via anon key in Supabase dashboard SQL editor. Verify `SUPABASE_SERVICE_ROLE_KEY` is not referenced in any client component.

---

### NFR-SEC-006: Idempotency (POST Replay Protection)

| Aspect | Value |
|--------|-------|
| Target | Same `Idempotency-Key` + same payload → replay response. Same key + different payload → 409. No key → 400. |
| Implementation | `beginIdempotentRequest()` computes SHA-256 of sorted-JSON payload, looks up `(user_id, endpoint, key)`. On match: returns snapshot (replay). On hash mismatch: 409. On no row: inserts pending row. `recordIdempotencyResult()` / `discardIdempotencyResult()` complete the lifecycle. |
| Evidence | `lib/api/idempotency.ts:54-122` — full begin/record/discard pipeline. `lib/api/idempotency.ts:24-25` — `Idempotency-Key` header, `^[\w-]{8,128}$` pattern. `lib/api/idempotency.ts:176-198` — `stableStringify()` + `sha256Hex()` for deterministic hashing. |

This is well-implemented. The stable-stringify ensures property order does not affect the hash. Keys are validated with a regex. The 24-hour TTL on idempotency rows is implied by the table design (no explicit TTL — rows remain until a cleanup job runs; not yet implemented).

**QA-relevant**: test replay with identical payload returns same response + status. Test different payload with same key returns 409. Test missing header returns 400. Test invalid key format returns 400.

---

### NFR-SEC-007: Personal Access Token (PAT) Security

| Aspect | Value |
|--------|-------|
| Target | Tokens unguessable, revocable, expiry-capable. Raw secret returned exactly once at mint time. |
| Implementation | 32-byte random secret (256 bits) → base64url. First 12 chars = `token_prefix` (indexed for O(1) lookup). SHA-256 of full secret stored in sibling secret table. `bk_pat_<prefix>.<remainder>` format returned to caller. `revoked_at` + `expires_at` columns checked on every verification. |
| Evidence | `lib/api/pat.ts:41-42` — `generateSecret(32)` → `secret.slice(0, 12)` = prefix. `lib/api/pat.ts:76` — `bk_pat_<prefix>.<secret>` format. `supabase/migrations/0008_access_tokens.sql:21-37` — table schema with `revoked_at`, `expires_at`, `scopes[]`. `lib/api/middleware/bearer.ts:92-97` — verification checks hash, revoked_at, expires_at. |

The prefix-lookup design prevents enumeration: an attacker cannot iterate over possible tokens because they need the full secret to pass the hash check. The 12-char prefix from a 32-byte base64url secret provides ~72 bits of entropy — no practical collision risk.

**QA-relevant**: verify mint endpoint returns token exactly once (re-GET returns 404 or no token field). Test revocation (mint → revoke → verify returns 401). Test expiry (mint with 1s TTL → wait → verify returns 401). Test prefix collision scenario (theoretical — seed DB with same prefix, verify both tokens still work).

---

## 4. Reliability

### NFR-REL-001: Error Handling

| Aspect | Value |
|--------|-------|
| Target | Every API error returns structured envelope `{ error: { code, message, details?, request_id? } }`. No raw stack traces in production. |
| Implementation | `withApiHandler()` catches all throws. `ApiError` → mapped status code + envelope. `ZodError` → 422. Unknown errors → 500 with `request_id`. |
| Evidence | `lib/api/handler.ts:27-61` — wrapper catch block. `lib/api/handler.ts:64-86` — `toApiError()` mapping. `lib/api/error-envelope.ts:51-78` — `ApiError` class + `errorResponse()`. |

The centralized handler wrapper is a strong pattern. Every route uses it. Unknown errors are logged as `error` level with the `request_id` so users can quote it in bug reports.

**QA-relevant**: trigger a deliberate `throw new Error('boom')` in a test route, verify 500 + `request_id` in response, verify log line on stdout.

---

### NFR-REL-002: Health Endpoint

| Aspect | Value |
|--------|-------|
| Target | `/api/v1/health` returns `{ ok: true, service, env, ts }` within 200ms. |
| Implementation | `GET /api/v1/health` — `force-dynamic` (never cached). Returns service name, environment, and timestamp. |
| Evidence | `app/api/v1/health/route.ts:4` — `export const dynamic = 'force-dynamic';`. `app/api/v1/health/route.ts:6-12` — returns `{ ok: true, service: 'bunkai-tms', env, ts }`. |

No dependency checks (no DB ping, no Supabase connectivity probe). This is a liveness probe only — it confirms the Next.js function is alive, not that it can serve traffic.

**QA-relevant**: test health endpoint returns 200. Test it responds within 200ms cold start. Consider adding a `/api/v1/health/ready` readiness probe that pings Supabase.

---

### NFR-REL-003: Retry Strategy

| Aspect | Value |
|--------|-------|
| Target | Transient failures (network blip, Supabase restart) should be retried with exponential backoff (inferred). |
| Implementation | **GAP** — no retry logic found in application code. |
| Evidence | No `retry`, `p-retry`, or backoff utility found. Supabase client uses default settings (no custom `fetch` with retry). `lib/supabase/admin.ts:7-17` — no retry configuration. |

The only "retry" in the codebase is the fire-and-forget `touchLastUsed()` in bearer.ts:105, which swallows errors. All Supabase queries are fire-once. Network blips during a request result in 500 to the caller.

**QA-relevant**: simulate a transient Supabase connection failure (e.g., kill the connection pool mid-request). Verify 500 is returned. Baseline for future retry middleware.

---

### NFR-REL-004: Graceful Degradation

| Aspect | Value |
|--------|-------|
| Target | Non-critical failures (audit log, last_used_at update) must not fail the primary request. |
| Implementation | Partially implemented. `touchLastUsed()` is fire-and-forget with try/catch. `logRequest()` never throws. |
| Evidence | `lib/api/middleware/bearer.ts:129-139` — `async function touchLastUsed()` with try/catch swallow. `lib/api/logging.ts:18-33` — `logRequest()` returns void, never throws. |

The audit trail (`activity_log`) writes via service_role — if the write fails, the main request still succeeds (handler does not await the log insert in most paths). This is good. However, idempotency operations (`beginIdempotentRequest`) do throw on DB failure — correctly, because idempotency is critical to correctness.

**QA-relevant**: verify that a `touchLastUsed` failure does not fail the auth request. Verify that a `logRequest` failure does not propagate to the response.

---

### NFR-REL-005: Structured Logging

| Aspect | Value |
|--------|-------|
| Target | Every API request produces one JSON log line with `request_id`, `method`, `path`, `status`, `duration_ms`. |
| Implementation | `withApiHandler` calls `logRequest()` on both success and error paths. JSON to stdout via `console.log`/`console.warn`/`console.error`. |
| Evidence | `lib/api/handler.ts:37-43` — success log. `lib/api/handler.ts:50-58` — error/warn log. `lib/api/logging.ts:18-33` — `logRequest()` implementation. |

No log aggregation drain is configured (no Vercel Log Drains, no external collector). Logs are only available in Vercel's runtime logs UI.

**QA-relevant**: trigger requests and verify JSON lines appear in Vercel logs. Verify `request_id` is consistent across error and success logs for the same request.

---

## 5. Scalability

### NFR-SCALE-001: Stateless Design

| Aspect | Value |
|--------|-------|
| Target | No in-memory state. Any instance can serve any request. |
| Implementation | Session in cookie (Supabase GoTrue JWT). No `globalThis` state, no in-memory caches. Workspace context derived from DB on every request. |
| Evidence | `middleware.ts:22-40` — Supabase SSR client reads session from cookie. `lib/api/auth.ts:33-34` — `getUser()` reads session from cookie, not server memory. `.env` + `lib/env.ts` — all config from env vars. |

This is the strongest scalability property the app has. Because it runs on Vercel (serverless), horizontal scaling is automatic. Cold starts are the only concern — mitigated by Vercel's function keep-warm for Pro plans.

**QA-relevant**: test that two concurrent requests from different users produce no cross-contamination. Test that a request mid-way through handler execution survives a function instance swap (not directly testable — rely on the stateless design).

---

### NFR-SCALE-002: Database Scaling

| Aspect | Value |
|--------|-------|
| Target | Read-heavy workloads should be distributable across replicas (inferred). |
| Implementation | **GAP** — no read replicas configured. No connection pooler visible beyond Supabase's default PgBouncer. Supabase Pro/Team plans support read replicas but none are provisioned for this project. |
| Evidence | No `pgbouncer` config files. `lib/supabase/admin.ts:7-17` — uses default `createClient` without pool config. |

The app uses Supabase's managed Postgres with default connection pooling. Workspace-level tenancy provides a natural sharding boundary — in a multi-region future, different workspaces could be routed to different DB regions.

**QA-relevant**: benchmark with increasing concurrent connections. Measure Supabase connection pool exhaustion point. Flag if > 20 concurrent requests start queueing.

---

### NFR-SCALE-003: Asynchronous Processing

| Aspect | Value |
|--------|-------|
| Target | Long-running operations (bulk ATC import, report generation) should be async with status polling (inferred). |
| Implementation | **GAP** — no message queues, no background job system. No `bullmq`, `pg-boss`, `SQS`, or `Inngest`. No cron jobs. |
| Evidence | No queue or job-related dependencies. No `app/api/v1/jobs/` or similar endpoint. Activity log writes are synchronous (within the request handler). |

All operations are synchronous today. This works for the current workload (single-ATC CRUD) but will become a bottleneck for bulk operations. The idempotency system could serve as the foundation for an async job system (pending row → worker picks up → marks succeeded).

**QA-relevant**: test bulk operations (e.g., import 100 ATCs). Measure response time. Establish baseline for future async pipeline.

---

### NFR-SCALE-004: Multi-Tenant Isolation

| Aspect | Value |
|--------|-------|
| Target | Workspace = tenant boundary. No cross-tenant data leakage. |
| Implementation | `workspace_id` FK chain on every entity. RLS policies resolve workspace membership with EXISTS subqueries. DB-level isolation (no schema-per-tenant, no separate DBs). |
| Evidence | `supabase/migrations/0001_tenancy.sql:27-48` — `workspaces` + `workspace_members` tables. `supabase/migrations/0004_atcs.sql:92-107` — RLS SELECT policy resolving workspace via `projects.workspace_id`. |

Pooled tenancy (single DB, RLS-enforced) is cost-effective at MVP scale. The natural sharding key is workspace — future migration to separate DBs per enterprise customer would require minimal schema changes because the `workspace_id` FK is already the root of every entity chain.

**QA-relevant**: create two workspaces, add user to workspace A only, verify all workspace B endpoints return empty results (not errors, not partial data). Verify RLS policy is enforced even with direct Supabase client (not just through the API).

---

## 6. Observability

### NFR-OBS-001: Request Logging

| Aspect | Value |
|--------|-------|
| Target | One structured JSON line per request: `{ level, ts, component, request_id, method, path, status, duration_ms }`. |
| Implementation | Implemented. `logRequest()` called by `withApiHandler` on both success and error paths. `x-request-id` header propagated on every response. |
| Evidence | `lib/api/handler.ts:37-43,50-58` — log calls. `lib/api/logging.ts:18-33` — logger implementation. `lib/api/request-id.ts:6-12` — request ID generation. |

No log drain configured. Logs are only visible in Vercel's per-deployment runtime logs. No structured log aggregation (no Loki, Datadog, Splunk, etc.).

**QA-relevant**: verify JSON log shape is parseable by `jq`. Verify `request_id` links request/response pairs across logs.

---

### NFR-OBS-002: Application Performance Monitoring (APM)

| Aspect | Value |
|--------|-------|
| Target | Distributed tracing across Vercel Edge → Next.js → Supabase. Error tracking with alerts. |
| Implementation | **GAP** — no APM integration. No Sentry, DataDog, NewRelic, or OpenTelemetry. |
| Evidence | No APM-related packages. No `sentry`, `dd-trace`, `@opentelemetry/*`. No `SENTRY_DSN` env var. |

This is the highest-priority observability gap. Without APM, the team is blind to:
- End-to-end latency breakdown (how much is Supabase vs app logic?)
- Error rate trends
- User-impacting errors in production before users report them

**QA-relevant**: recommend `@sentry/nextjs` as the lowest-friction path. Test error capture in dev before deploying. Verify PII is not sent to Sentry.

---

### NFR-OBS-003: Metrics & Dashboards

| Aspect | Value |
|--------|-------|
| Target | Request rate, error rate, latency percentiles, DB query performance. |
| Implementation | **GAP** — no metrics collection. No `prom-client`, OpenTelemetry metrics, or custom metric counters. |
| Evidence | No metrics-related code or dependencies. No `/metrics` endpoint for Prometheus scraping. |

Vercel Analytics provides basic Web Vitals for the frontend, but there is no API-level metric collection. The structured logs could serve as a metrics source if drained to a log aggregator.

**QA-relevant**: test whether Vercel's built-in Analytics is enabled. Define a minimal set of RED metrics (Rate, Errors, Duration) per endpoint. Future: add `prom-client` counter/gauge in `withApiHandler`.

---

### NFR-OBS-004: Alerting

| Aspect | Value |
|--------|-------|
| Target | Slack/email alert on error rate spike, health check failure, or elevated latency. |
| Implementation | **GAP** — no alerting configured. No PagerDuty, OpsGenie, or Slack webhook integration. |
| Evidence | No alerting configuration or dependencies. |

This depends on first having APM or metrics (NFR-OBS-002 / NFR-OBS-003). Until then, alerting is limited to manual Vercel log inspection.

**QA-relevant**: define alert thresholds (e.g., error rate > 5% for 5 min → alert). Test alert flow once APM is integrated.

---

### NFR-OBS-005: Distributed Tracing

| Aspect | Value |
|--------|-------|
| Target | End-to-end trace from `x-request-id` through Next.js → Supabase and back. |
| Implementation | **GAP** — no tracing instrumentation. No W3C trace context propagation. No OpenTelemetry. |
| Evidence | `lib/api/request-id.ts` — `x-request-id` header exists but is not propagated to Supabase queries. No traceparent/tracestate headers. |

The `x-request-id` header is generated and returned on responses, but it is not forwarded to Supabase (PostgREST does not accept arbitrary headers). This means the trace breaks at the DB boundary.

**QA-relevant**: verify `x-request-id` is present on error response bodies (for bug-report correlation). Future: propagate as a SQL comment or custom header when Supabase adds support.

---

## 7. Compliance

### GDPR

| Status | Notes |
|--------|-------|
| **Needs Review** | The app handles user email addresses (auth.users) and workspace member data. No data export mechanism found. No data deletion mechanism beyond Supabase's built-in auth user deletion. No cookie consent banner. No privacy policy page found. |

### SOC 2

| Status | Notes |
|--------|-------|
| **Needs Review** | Supabase itself is SOC 2 compliant. The application layer needs: audit log completeness (partially covered by `activity_log` table + `withApiHandler` logging), access review process (not implemented), change management (git history covers this), and incident response procedure (not documented). |

---

## 8. Discovery Gaps

These areas could not be assessed from the codebase alone and require infrastructure access or team interviews:

| Gap | Required Access | Priority |
|-----|----------------|----------|
| Supabase plan tier (determines connection pool limits, backup frequency, point-in-time recovery) | Supabase dashboard | HIGH |
| Vercel plan tier (determines function timeout, concurrency limits, log retention) | Vercel dashboard | HIGH |
| Custom domain DNS + SSL configuration | DNS provider + Vercel dashboard | MEDIUM |
| Database backup strategy and RPO/RTO | Supabase dashboard | HIGH |
| Secrets rotation policy (SUPABASE_SERVICE_ROLE_KEY rotation cadence) | Team interview | MEDIUM |
| Incident response runbook | Team interview | MEDIUM |
| Vercel environment variable audit (are all env vars documented in `.env.example`?) | `.env.example` + Vercel dashboard | LOW |

---

## 9. QA Relevance & Suggested Tools

### Testable NFRs (directly verifiable today)

| NFR | Test Type | Tool |
|-----|-----------|------|
| NFR-PERF-001 (response time) | Load test | k6, Artillery, or `bun test` with concurrency |
| NFR-PERF-003 (DB query perf) | SQL profiling | Supabase SQL Editor `EXPLAIN ANALYZE` |
| NFR-PERF-004 (OpenAPI caching) | HTTP header check | `curl -I /api/openapi` |
| NFR-SEC-001..007 (auth/authZ/input/PAT/idempotency) | Functional + penetration | KATA E2E tests + manual exploratory |
| NFR-SEC-003 (CSP/security headers) | Automated scan | OWASP ZAP, Mozilla Observatory |
| NFR-REL-001 (error envelope) | Contract test | KATA API tests asserting error shape |
| NFR-REL-002 (health endpoint) | Smoke test | `curl /api/v1/health` in CI |
| NFR-REL-005 (structured logging) | Log parse test | `jq` parse of Vercel log output |
| NFR-SCALE-001 (statelessness) | Concurrency test | k6 with multiple virtual users |
| NFR-SCALE-004 (tenant isolation) | Functional test | KATA E2E: cross-workspace access attempts |
| NFR-OBS-001 (request logging) | Log validation | Manual verification in Vercel dashboard |

### Tools by NFR Category

| Category | Primary Tool | Rationale |
|----------|-------------|-----------|
| Performance | k6 (Grafana) | Scriptable, CI-friendly, good for API load testing. Artillery as lighter alternative. |
| Security | OWASP ZAP | Free, automated scanning for headers, injection, auth issues. Pair with manual Burp Suite for deeper tests. |
| Reliability | KATA API tests | Already in framework. Add `withTimeout` wrapper for time-budget tests. |
| Observability | Vercel Logs + jq | Parse JSON log output. Future: set up Vercel Log Drain to a collector. |

### NFRs Not Directly Testable (require infrastructure)

- NFR-PERF-002 (rate limiting) — gap, not yet implemented
- NFR-REL-003 (retry strategy) — gap, not yet implemented
- NFR-REL-004 (graceful degradation) — testable via fault injection if retry is added
- NFR-SCALE-002 (DB scaling) — requires Supabase plan upgrade
- NFR-SCALE-003 (async processing) — gap, not yet implemented
- NFR-OBS-002..005 (APM/metrics/alerting/tracing) — gaps, not yet implemented
- Compliance (GDPR, SOC2) — requires legal review + team interview
