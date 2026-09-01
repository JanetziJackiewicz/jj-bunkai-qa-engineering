# Bug Report Template

> Format-reference guide. Per-ticket content is synced from Jira via `/sprint-testing` — this template defines the expected shape, not a per-bug authoring target.

---

## One-Line Summary

```
[KEY] — [WHAT BROKE] in [WHERE] under [WHEN / CONDITIONS]
```

**Example:** `BK-99 — Login returns 500 after email confirmation when session token is stale`

---

## Environment

| Field | Value |
|---|---|
| **Environment** | `staging` / `production` / `local` |
| **URL** | `https://staging-upexbunkai.vercel.app/...` |
| **Browser / Client** | Chrome 126, Firefox 128, curl, Postman |
| **OS** | Windows 11, macOS 14, Linux |
| **User / Tenant** | test-user@example.com / tenant-slug |
| **Build / Commit** | `abc1234` or release tag (optional) |

---

## Steps to Reproduce

Numbered, minimal, reproducible. Each step must be atomic.

```
1. Navigate to [URL]
2. Log in as [role / user]
3. Click [element]
4. Observe [outcome]
```

---

## Expected vs Actual

| | Description |
|---|---|
| **Expected** | What SHOULD happen per acceptance criteria or business rules |
| **Actual** | What ACTUALLY happens (error message, blank screen, wrong data, crash) |

---

## Evidence

```
[Screenshots]
  - screenshot-1.png — [what it shows]

[Console Logs]
  - console-error.log — [key lines]

[Network Trace]
  - POST /api/login → 500 (request #4 in HAR)
  - Response body: {"error": "stale_session_token"}

[Video / Recording]
  - repro-recording.mp4 (00:12–00:23)
```

---

## Impact

### Severity Guide

| Severity | Definition | Example |
|---|---|---|
| **Critical** | System down, data loss, security breach, all users blocked | Login broken for all tenants; SQL injection |
| **High** | Core feature broken, no workaround, major user impact | Cannot create projects; billing flow fails |
| **Medium** | Feature degraded, workaround exists, limited user scope | Filter broken but search works; one tenant affected |
| **Low** | Cosmetic, edge case, minor inconvenience | Misaligned label; typo in help text |

### Affected Users / Tenants

- Tenant scope: `all` / `specific-tenant-slug` / `single-user`

---

## Regression

- [ ] This is a **regression** (previously worked)
  - Last known working version: `v1.2.3` / commit `abc1234`
  - Suspected cause: PR #NNN / deploy date YYYY-MM-DD

---

## Discovery Gaps

| # | Gap | Impact |
|---|---|---|
| 1 | Bug taxonomy fields (error_type, severity, root_cause) defined in `.agents/jira-required.yaml` — not verified as present in the BK project | Bug classification may fall back to unstructured comments |
| 2 | No standard evidence capture tooling configured — screenshots/logs are ad-hoc | Evidence quality varies per bug; harder to triage |
| 3 | Severity options in Jira use Spanish labels (`critica`, `mayor`, `menor`, `moderada`, `trivial`) — mapping to EN equivalents (Critical/High/Medium/Low) may cause confusion in cross-language teams | Misclassification risk during shift-left triage |
| 4 | No automated error-tracking integration (Sentry, Datadog, etc.) confirmed for staging/production | Root cause analysis relies on manual log collection |
