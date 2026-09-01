# Risk Assessment — Bunkai TMS

> Generated: 2026-07-16
> Phase 1: Project Assessment

## Risk 1: Zero Test Coverage in Target App

- **Severity**: HIGH
- **Description**: The target repo (`upex-bunkai-tms`) has no test files, no test scripts, and no test framework dependencies. The entire application (15 API endpoints, 20 DB tables, RBAC, multi-tenancy) runs with zero automated verification.
- **Impact**: Every deployment is a blind push. Bugs in auth, RLS, or data integrity go undetected until users report them. Regression risk compounds with every feature.
- **Recommendation**: This QA repo provides the test framework. After `/adapt-framework`, write critical-path tests first (auth, workspace creation, ATC CRUD). Then expand to role-based and API contract tests.
- **Owner**: QA Engineering

## Risk 2: No CI/CD Pipeline

- **Severity**: MEDIUM
- **Description**: No `.github/workflows/` directory exists. Quality gates (lint, types, format) exist as manual `bun run` scripts but are not enforced automatically.
- **Impact**: A PR can merge with type errors or lint violations. No automated test execution on push/PR.
- **Recommendation**: Configure GitHub Actions with at minimum: lint + typecheck + test suite on PR. Add Vercel deployment checks.
- **Owner**: Dev + QA

## Risk 3: Secret Isolation Depends on DB Roles

- **Severity**: MEDIUM
- **Description**: The 0011 migration isolated token secrets into sibling tables with no grants for `qa_inspector_ro` and `qa_inspector_rw` roles. This security model depends on the Supabase dashboard configuration — if the QA roles were misconfigured, secrets could be exposed.
- **Impact**: Exposure of PAT hashes or magic-link tokens to QA database roles would compromise all API access and authentication.
- **Recommendation**: Verify QA role grants in Supabase dashboard. Add a test that confirms QA roles receive empty results from secret tables.
- **Owner**: Dev + QA

## Risk 4: Email Sending Not Active in MVP

- **Severity**: LOW
- **Description**: Resend is configured (API key, dependency) but email sending is not triggered in the current implementation. Invite links and magic links are returned in API responses or logged to stdout instead of being emailed.
- **Impact**: Cannot test end-to-end email flows (magic link UX, invite redemption UX). No risk of spamming real users in test environment.
- **Recommendation**: Mock Resend in test environment. When email goes live, add E2E tests with Resend test mode or mailpit/mailhog.
- **Owner**: QA Engineering
