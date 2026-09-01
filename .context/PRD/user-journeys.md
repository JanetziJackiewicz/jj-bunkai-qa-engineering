# Bunkai TMS — User Journeys

> Multi-tenant test management system. Next.js 15 + Supabase. Magic-link auth, ATC editor with Monaco, CLI PAT access via v1 API.

---

## 1. Route Map

### 1.1 Public Routes (no auth)

| Route | Method | Purpose | Evidence |
|-------|--------|---------|----------|
| `/` | GET | Redirect to `/login` | `app/page.tsx` |
| `/login` | GET | Magic-link email form | `app/(auth)/login/page.tsx` |
| `/auth/callback` | GET | Supabase OTP exchange handler | `app/(auth)/auth/callback/route.ts` |
| `/invites/accept` | GET/POST | Invite token redemption (public, token-bound) | `app/invites/accept/page.tsx` |
| `/design-tokens` | GET | Visual design reference | `app/design-tokens/page.tsx` |
| `/qa` | GET | QA tooling page | `app/qa/page.tsx` |

### 1.2 Protected Routes (auth required)

| Route | Method | Purpose | Evidence |
|-------|--------|---------|----------|
| `/onboarding` | GET/POST | First workspace creation | `app/(auth)/onboarding/page.tsx` |
| `/projects` | GET | Project listing page | `app/(app)/projects/page.tsx` |
| `/workspaces/[id]/members` | GET | Member management page | `app/(app)/workspaces/[id]/members/page.tsx` |

### 1.3 Dynamic Routes (auth required, parameterized)

| Route | Method | Purpose | Evidence |
|-------|--------|---------|----------|
| `/projects/[projectSlug]` | GET | Project detail: ATC table + module tree sidebar | `app/(app)/projects/[projectSlug]/page.tsx` |
| `/projects/[projectSlug]/atcs/[atcId]` | GET/PUT | ATC editor (Monaco, steps, assertions, AC anchoring) | `app/(app)/projects/[projectSlug]/atcs/[atcId]/page.tsx` |

---

## 2. Journey 1 — First-Time Onboarding

### 2.1 Diagram

```mermaid
journey
  title First-Time User Onboarding
  section Authentication
    Landing page: 1: User
    Login form: 2: User
    Submit email: 3: User
    Receive magic link: 4: System
    Click magic link: 5: User
    OTP exchange: 6: Supabase
    Session established: 7: System
  section Onboarding
    Redirected to /onboarding: 8: System
    Create workspace form: 9: User
    Workspace persisted: 10: System
    Redirected to /projects: 11: System
```

### 2.2 Step-by-Step

| Step | Page | Action | Next | Evidence |
|------|------|--------|------|----------|
| 1 | `/` | User visits root URL | Redirect to `/login` | `app/page.tsx` |
| 2 | `/login` | User enters email in magic-link form | Submit triggers POST | `app/(auth)/login/page.tsx` |
| 3 | `/login` | System calls Supabase `signInWithOtp` + sends email | User checks inbox | Supabase Auth client |
| 4 | Inbox | User clicks magic link (contains `token_hash` + `type=email`) | Browser opens `/auth/callback` | Supabase email template |
| 5 | `/auth/callback` | Route handler calls `verifyOtp` + exchanges for session cookie | Redirect based on workspace state | `app/(auth)/auth/callback/route.ts` |
| 6 | — | Middleware checks session; if no workspace → `/onboarding` | `/onboarding` rendered | `middleware.ts` |
| 7 | `/onboarding` | User fills workspace name + slug; submits | POST creates workspace via API | `app/(auth)/onboarding/page.tsx` |
| 8 | — | System creates workspace, assigns owner role, sets active workspace cookie | Redirect to `/projects` | `app/api/v1/workspaces/route.ts` |
| 9 | `/projects` | User sees empty project list + CTA to create first project | Onboarding complete | `app/(app)/projects/page.tsx` |

### 2.3 Error Paths

| Error | Trigger | Expected Behavior |
|-------|---------|-------------------|
| Invalid magic link | Expired or already-used token | `/auth/callback` shows error, redirects to `/login` with `?error=invalid_link` |
| Email not registered | `signInWithOtp` with unknown email | Still returns 200 (anti-enumeration); no email sent |
| Duplicate workspace slug | Slug already taken during onboarding | Form validation error inline on `/onboarding` |
| Session expired mid-onboarding | Token expires before workspace creation | Redirect back to `/login` |
| Rate limit hit | Too many magic-link requests | `/login` shows rate-limit toast |

### 2.4 Success Criteria

- [ ] User can complete login → onboarding → project listing in under 60 seconds
- [ ] Magic link is one-time-use; replay fails
- [ ] Workspace slug is globally unique across all tenants
- [ ] Active workspace cookie is set after onboarding
- [ ] Owner role is assigned to the creating user
- [ ] Redirect to `/projects` happens without intermediate flash

---

## 3. Journey 2 — ATC Authoring

### 3.1 Diagram

```mermaid
journey
  title ATC Authoring Workflow
  section Navigation
    Project list: 1: User
    Select project: 2: User
    Module tree sidebar: 3: UI
    Select module: 4: User
    ATC table: 5: UI
  section Creation
    Click "New ATC": 6: User
    ATC editor opens: 7: System
    Write steps: 8: User
    Write assertions: 9: User
    Anchor acceptance criteria: 10: User
    Save: 11: User
    ATC appears in table: 12: System
```

### 3.2 Step-by-Step

| Step | Page | Action | Next | Evidence |
|------|------|--------|------|----------|
| 1 | `/projects` | User views project list; clicks a project | Navigate to `/projects/[projectSlug]` | `app/(app)/projects/page.tsx` |
| 2 | `/projects/[projectSlug]` | Module tree sidebar renders on left; ATC table on right | User navigates module hierarchy | `app/(app)/projects/[projectSlug]/page.tsx` |
| 3 | `/projects/[projectSlug]` | User expands module tree, selects a module | ATC table filters to selected module | Module tree component |
| 4 | `/projects/[projectSlug]` | User clicks "New ATC" or "Create" button | ATC editor route opens: `/projects/[projectSlug]/atcs/new` | ATC table component |
| 5 | `/projects/[projectSlug]/atcs/new` | Monaco editor loads with empty template | User begins editing | `app/(app)/projects/[projectSlug]/atcs/[atcId]/page.tsx` |
| 6 | `/projects/[projectSlug]/atcs/[atcId]` | User writes test steps (action descriptions) | User writes assertions | Monaco editor |
| 7 | `/projects/[projectSlug]/atcs/[atcId]` | User writes expected-result assertions | User links acceptance criteria | Monaco editor |
| 8 | `/projects/[projectSlug]/atcs/[atcId]` | User anchors ATC to one or more ACs via reference picker | User clicks Save | AC anchoring UI |
| 9 | — | System persists ATC via API; returns to project detail | ATC appears in filtered table | API route |
| 10 | `/projects/[projectSlug]` | User sees new ATC in table with title, module, AC links | User can click to re-edit | ATC table component |

### 3.3 Error Paths

| Error | Trigger | Expected Behavior |
|-------|---------|-------------------|
| Unsaved changes lost | Navigate away without saving | Browser `beforeunload` warning or draft auto-save |
| Concurrent edit conflict | Two users edit same ATC | Optimistic lock; show conflict resolution prompt |
| Invalid ATC JSON | Monaco content is not valid ATC schema | Validation error inline in editor |
| Module parent deleted | Module removed while editing ATC | ATC saved as orphan; surface warning |
| Network failure on save | API unavailable during save | Retry prompt; preserve editor state |
| Slug mismatch | Editing ATC from wrong project URL | 404 or redirect to correct project |

### 3.4 Success Criteria

- [ ] ATC editor loads Monaco with language support in under 2 seconds
- [ ] Save persists all fields: title, description, steps, assertions, linked ACs, module
- [ ] Module tree reflects real-time hierarchy (lazy-loaded children)
- [ ] AC anchoring supports multi-select (one ATC → many ACs)
- [ ] ATC table supports inline actions: edit, delete, duplicate
- [ ] Editor supports keyboard shortcuts (Ctrl+S to save)
- [ ] Unsaved changes are preserved on accidental navigation (draft or confirm dialog)

---

## 4. Journey 3 — Team Invitation

### 4.1 Diagram

```mermaid
journey
  title Team Invitation Flow
  section Admin Side
    Open member management: 1: Admin
    Issue invite: 2: Admin
    Copy invite link: 3: Admin
    Share link externally: 4: Admin
  section Invitee Side
    Receive invite link: 5: Invitee
    Open /invites/accept: 6: Invitee
    Token validated: 7: System
    Joined workspace: 8: System
  section Admin Verify
    See new member in list: 9: Admin
    Assign role if needed: 10: Admin
```

### 4.2 Step-by-Step

| Step | Page | Action | Next | Evidence |
|------|------|--------|------|----------|
| 1 | `/workspaces/[id]/members` | Admin (role admin/owner) navigates to member management | Member list + invite controls rendered | `app/(app)/workspaces/[id]/members/page.tsx` |
| 2 | `/workspaces/[id]/members` | Admin clicks "Invite Member"; system calls `POST /api/v1/workspaces/[id]/invites` | Invite record created with token | API invite endpoint |
| 3 | `/workspaces/[id]/members` | Invite link displayed (contains token); Admin copies it | Admin shares link via email/chat | Invite UI |
| 4 | — | Invitee receives link (e.g. `https://app.bunkai.com/invites/accept?token=xxx`) | Invitee clicks link | External channel |
| 5 | `/invites/accept` | Token extracted from URL; system calls `POST /api/v1/invites/accept` | Token validated, session checked | `app/invites/accept/page.tsx` |
| 6 | `/invites/accept` | If invitee is not logged in → redirect to `/login` first, then back to `/invites/accept` | Invitee authenticates | Auth redirect |
| 7 | `/invites/accept` | Token redeemed; invitee added to workspace with member role | Redirect to `/projects` | Invite accept API |
| 8 | `/workspaces/[id]/members` | Admin refreshes member list; sees new member | Admin can change role if needed | Member list refresh |

### 4.3 Error Paths

| Error | Trigger | Expected Behavior |
|-------|---------|-------------------|
| Expired invite | Token past TTL | `/invites/accept` shows "Invite expired" + contact-admin prompt |
| Already-redeemed invite | Same token used twice | `/invites/accept` shows "Invite already used" |
| Invalid/fake token | Malformed or non-existent token | `/invites/accept` shows generic "Invalid invite" |
| Invitee not authenticated | No session when accepting | Redirect to `/login?redirect=/invites/accept?token=xxx` |
| Workspace full | Member limit reached | Admin sees error when issuing invite |
| Admin revoked invite | Token deleted via `DELETE /invites/[inviteId]` | `/invites/accept` shows "Invite revoked" |
| Rate limit | Too many invite accepts from same IP | 429; cooldown message |

### 4.4 Success Criteria

- [ ] Admin can issue invite in under 3 clicks
- [ ] Invite tokens are single-use; replay fails
- [ ] Invite tokens expire after configured TTL (default: 7 days)
- [ ] Invitee joins with correct default role (member)
- [ ] Accept works for both authenticated and unauthenticated users (redirect flow)
- [ ] Admin can revoke unclaimed invites
- [ ] Invite link survives sharing across channels (token in URL query param)

---

## 5. Journey 4 — CLI/API PAT Access

### 5.1 Diagram

```mermaid
journey
  title CLI PAT Token Lifecycle
  section Minting
    Open token management: 1: Developer
    Create PAT: 2: Developer
    Token returned once: 3: System
    Copy and store: 4: Developer
  section Usage
    Include Bearer header: 5: Developer
    API authenticates: 6: System
    Operations succeed: 7: System
  section Revocation
    Token compromised: 8: Developer
    Revoke PAT: 9: Developer
    Token invalidated: 10: System
```

### 5.2 Step-by-Step

| Step | Page | Action | Next | Evidence |
|------|------|--------|------|----------|
| 1 | UI (tokens page or settings) | Developer navigates to PAT management | Token list rendered | Token management UI |
| 2 | UI | Developer clicks "Create Token"; provides label | `POST /api/v1/tokens` called | `app/api/v1/tokens/route.ts` |
| 3 | UI | System generates PAT; returns full token **once** (never stored server-side after hashing) | Developer copies token | Token generation logic |
| 4 | — | Developer stores token securely (env var, secrets manager) | Ready for API calls | — |
| 5 | CLI/script | Developer includes `Authorization: Bearer <pat>` in API requests | API validates via dual-mode auth middleware | API auth middleware |
| 6 | — | Middleware checks: Supabase session cookie → if none → PAT Bearer header → if none → 401 | Request proceeds with user context | `middleware.ts` / API auth |
| 7 | — | API operations execute with token owner's permissions (role-scoped) | Results returned | All API routes |
| 8 | UI | Developer navigates to PAT list; identifies token to revoke | Clicks "Revoke" | Token management UI |
| 9 | — | `DELETE /api/v1/tokens/[id]` called | Token soft-deleted or hard-deleted | `app/api/v1/tokens/[id]/route.ts` |
| 10 | — | Any subsequent request with revoked token → 401 | Developer rotates to new token | API auth middleware |

### 5.3 Error Paths

| Error | Trigger | Expected Behavior |
|-------|---------|-------------------|
| Token not copied on creation | User closes modal without copying | Token lost forever; must create new one |
| Expired PAT | Token past its expiry date | API returns 401 with `token_expired` code |
| Revoked PAT reused | Stale token in script after revocation | API returns 401 with `token_revoked` code |
| Malformed Bearer header | `Authorization: Bearer` with no token or wrong scheme | API returns 401 with `invalid_auth_header` |
| Token with insufficient role | Viewer PAT used for write operation | API returns 403 with `insufficient_role` |
| Token count limit | User exceeds max PATs per workspace | `POST /api/v1/tokens` returns 400 |

### 5.4 Success Criteria

- [ ] PAT is shown exactly once after creation; never retrievable again
- [ ] PAT is stored as a hash server-side (bcrypt or SHA-256)
- [ ] Dual-mode auth: session cookie takes precedence; PAT used as fallback
- [ ] PAT inherits issuer's workspace + role at creation time
- [ ] Revocation is immediate (no cache delay > 60s)
- [ ] PATs have configurable expiry (default: 90 days)
- [ ] Token list shows: label, last-used timestamp, expiry, status

---

## 6. Journey 5 — Headless Sign-In

### 6.1 Diagram

```mermaid
journey
  title Headless Sign-In Flow
  section Sign-Up
    CLI calls signup: 1: Developer
    PAT minted: 2: System
    Credentials returned: 3: System
  section Sign-In
    CLI calls signin: 4: Developer
    Validates credentials: 5: System
    PAT minted: 6: System
    PAT returned: 7: System
```

### 6.2 Step-by-Step

| Step | Page | Action | Next | Evidence |
|------|------|--------|------|----------|
| 1 | — | New developer calls `POST /api/v1/auth/signup` with email + password | Account created | `app/api/v1/auth/signup/route.ts` |
| 2 | — | System creates user in Supabase Auth + profiles table | PAT auto-minted | Auth signup logic |
| 3 | — | Response returns: `{ user, pat, expires_at }` | Developer stores PAT | API response |
| 4 | — | Returning developer calls `POST /api/v1/auth/signin` with email + password | Credentials validated via Supabase Auth | `app/api/v1/auth/signin/route.ts` |
| 5 | — | Supabase `signInWithPassword` verifies credentials | On success: PAT minted | Supabase Auth |
| 6 | — | System generates new PAT for this session | PAT included in response | Token generation logic |
| 7 | — | Response returns: `{ user, pat, expires_at }` | Developer uses PAT for subsequent calls | API response |

### 6.3 Error Paths

| Error | Trigger | Expected Behavior |
|-------|---------|-------------------|
| Invalid credentials | Wrong email or password on signin | 401 with `invalid_credentials` |
| Email already registered | Duplicate email on signup | 409 with `email_taken` |
| Weak password | Password fails strength check on signup | 400 with `weak_password` + requirements |
| Rate limit | Too many signin attempts | 429 with `rate_limited` + Retry-After header |
| Email not confirmed | Signin with unverified email (if enabled) | 403 with `email_not_confirmed` |
| Signup disabled | Admin disabled public registration | 403 with `registration_disabled` |

### 6.4 Success Criteria

- [ ] Signup returns PAT immediately (no email verification for CLI path)
- [ ] Signin returns fresh PAT per call (previous PATs remain valid until revoked)
- [ ] Passwords are never logged or returned in responses
- [ ] Rate limiting is per-IP for signin (brute-force protection)
- [ ] Headless flow does not require browser interaction at any step
- [ ] PAT expiry from headless signin matches global PAT expiry policy

---

## 7. Navigation Structure

```mermaid
graph TD
  subgraph public["Public (no auth)"]
    root["/ → redirect"] --> login["/login"]
    login --> callback["/auth/callback"]
    callback -->|session| auth_check{"Has workspace?"}
    invites_accept["/invites/accept"]
    design["/design-tokens"]
    qa["/qa"]
  end

  subgraph auth["Authenticated"]
    onboarding["/onboarding"]
    projects["/projects"]
    project_detail["/projects/[projectSlug]"]
    atc_editor["/projects/[projectSlug]/atcs/[atcId]"]
    members["/workspaces/[id]/members"]
  end

  auth_check -->|no| onboarding
  auth_check -->|yes| projects
  onboarding -->|workspace created| projects
  projects -->|click project| project_detail
  project_detail -->|new/edit ATC| atc_editor
  atc_editor -->|save| project_detail
  project_detail -->|back| projects
  projects -->|manage members| members
  members -->|back| projects
  invites_accept -->|not logged in| login
  invites_accept -->|redeemed| projects
```

---

## 8. Critical Paths

### 8.1 Happy Paths

| ID | Journey | Steps | Criticality |
|----|---------|-------|-------------|
| HP-01 | Onboarding | `/login` → magic link → `/auth/callback` → `/onboarding` → create workspace → `/projects` | P0 — blocks all first-time users |
| HP-02 | ATC Create | `/projects` → select project → create ATC → Monaco edit → save → table refresh | P0 — core product functionality |
| HP-03 | ATC Edit | `/projects` → select project → click existing ATC → Monaco edit → save → table refresh | P0 — core product functionality |
| HP-04 | Invite & Accept | Admin issues invite → invitee receives link → `/invites/accept` → joins workspace | P1 — multi-user value prop |
| HP-05 | PAT Mint & Use | Create PAT → copy token → `Authorization: Bearer` → API call succeeds | P1 — CLI integration |
| HP-06 | Headless Signin | `POST /api/v1/auth/signin` → credentials → PAT returned → subsequent API calls | P1 — headless onboarding |
| HP-07 | PAT Revoke | List PATs → revoke one → subsequent use → 401 | P1 — security lifecycle |
| HP-08 | Role-Scoped Access | Viewer tries write → 403; admin manages members → 200 | P0 — authorization integrity |

### 8.2 Unhappy Paths

| ID | Path | Trigger | Expected Behavior |
|----|------|---------|-------------------|
| UP-01 | Expired Magic Link | User clicks link after TTL | Error page + retry option |
| UP-02 | Workspace Slug Conflict | Duplicate slug during onboarding | Inline validation error |
| UP-03 | Concurrent ATC Edit | Two users save same ATC | Conflict resolution prompt |
| UP-04 | Session Expiry Mid-Edit | Token expires while editing ATC | Re-auth → preserve editor state |
| UP-05 | Expired Invite Token | Invitee clicks expired link | "Invite expired" + contact admin |
| UP-06 | Redeemed Invite Replay | Same invite link used twice | "Already used" error |
| UP-07 | Revoked PAT Used | Script uses revoked token | 401 → script fails cleanly |
| UP-08 | Rate-Limited Signin | Brute-force attempt | 429 + Retry-After |
| UP-09 | Email Already Registered | Duplicate email on signup | 409 + "email taken" |
| UP-10 | Network Failure on Save | API unreachable during ATC save | Retry prompt; preserve state |
| UP-11 | Unauthenticated Invite Accept | No session when visiting invite link | Redirect to `/login` → back to accept |
| UP-12 | Invalid ATC JSON | Malformed content in Monaco | Validation error; block save |
| UP-13 | Orphan Invite | Admin issues invite, then is removed from workspace | Invite remains valid; new invitee joins |
| UP-14 | Empty Workspace Deletion | Last member leaves | Owner-only permission to delete |

---

## 9. Discovery Gaps

| ID | Gap | Risk | Suggested Investigation |
|----|-----|------|------------------------|
| DG-01 | Onboarding multi-workspace | MEDIUM | Can a user onboard into an existing workspace via invite without creating their own? Document the "accept invite during onboarding" flow. |
| DG-02 | ATC module hierarchy depth | LOW | Is the module tree flat or nested? If nested, what is max depth? Document tree constraints. |
| DG-03 | ATC export/import | MEDIUM | Can ATCs be exported (JSON/CSV) or imported in bulk? This affects test migration use cases. |
| DG-04 | PAT scope granularity | HIGH | Are PATs workspace-scoped or global? Can a PAT be scoped to specific projects or operations (read-only vs read-write)? |
| DG-05 | Invite role assignment | MEDIUM | Can an admin assign a specific role during invite creation, or is it always "member" by default with post-join promotion? |
| DG-06 | Workspace slug immutability | LOW | Can a workspace slug be changed after creation? Implications for URL stability and bookmarks. |
| DG-07 | Session vs PAT conflict | MEDIUM | If a user has a valid session cookie AND sends a PAT Bearer header, which takes precedence? Dual-mode auth priority documented? |
| DG-08 | ATC AC anchoring model | HIGH | What is the AC data model? Are ACs inline in the ATC, linked from a separate AC store, or imported from Jira? |
| DG-09 | Magic link MVP behavior | HIGH | "No sending in MVP, returned in API." How does the user obtain the link? Is it displayed on-screen, logged to console, or available via admin panel? |
| DG-10 | Project-module-ATC relationship | MEDIUM | Is a project 1:1 with a module tree root, or can a project span multiple trees? What is the exact data model? |
| DG-11 | Role change audit trail | LOW | Are role changes (member → admin, admin → member) logged for audit? |
| DG-12 | Workspace soft-delete | MEDIUM | Is workspace deletion permanent or soft-delete with recovery window? |

---

## 10. QA Relevance

### 10.1 Critical E2E Scenarios (P0 — must pass every release)

| ID | Scenario | Journey | Data Needed |
|----|----------|---------|-------------|
| E2E-01 | New user completes onboarding and sees empty project list | Journey 1 | Fresh email, unique workspace slug |
| E2E-02 | User creates ATC with steps + assertions and sees it in table | Journey 2 | Test project, test module, valid ATC JSON |
| E2E-03 | User edits existing ATC, saves, changes persist | Journey 2 | Pre-existing ATC, modified fields |
| E2E-04 | Unauthenticated user cannot access `/projects` | Auth guard | No session cookie |
| E2E-05 | Viewer cannot delete an ATC | Authorization | User with viewer role, existing ATC |
| E2E-06 | Admin can manage members and issue invites | Journey 3 | Admin session, test invite email |
| E2E-07 | PAT authentication works for API calls | Journey 4 | Valid PAT, any authenticated endpoint |
| E2E-08 | Revoked PAT returns 401 on next use | Journey 4 | Recently revoked PAT |

### 10.2 High-Value Scenarios (P1 — must pass before sprint release)

| ID | Scenario | Journey | Data Needed |
|----|----------|---------|-------------|
| E2E-09 | Invitee accepts invite and appears in member list | Journey 3 | Valid invite link, new user session |
| E2E-10 | Headless signup → PAT returned → PAT usable | Journey 5 | Unique email + password |
| E2E-11 | Headless signin with existing credentials → PAT returned | Journey 5 | Registered email + password |
| E2E-12 | Concurrent ATC edit conflict detection | Journey 2 | Two sessions editing same ATC |
| E2E-13 | Expired magic link shows error with retry path | Journey 1 | Expired or already-used token |
| E2E-14 | Expired invite shows clear error message | Journey 3 | Expired invite token |
| E2E-15 | Rate limit on signin returns 429 | Journey 5 | Multiple rapid signin attempts |
| E2E-16 | Session expiry mid-edit preserves editor content | Journey 2 | Expiring session + unsaved ATC |

### 10.3 Edge Case Scenarios (P2 — nice to have)

| ID | Scenario | Journey | Data Needed |
|----|----------|---------|-------------|
| E2E-17 | User with session AND PAT: session takes precedence | Auth | Valid session + valid PAT |
| E2E-18 | Orphan invite after inviter leaves workspace | Journey 3 | Invite from ex-member |
| E2E-19 | Workspace slug immutability verification | Onboarding | Existing workspace |
| E2E-20 | ATC save with network failure → retry succeeds | Journey 2 | Network throttle/block |
| E2E-21 | Invite accept while not logged in → login → accept | Journey 3 | Valid invite, no session |
| E2E-22 | Multiple PATs per user → revoke one, others still work | Journey 4 | 2+ active PATs |
| E2E-23 | Browser back/forward during onboarding | Journey 1 | Mid-onboarding state |
| E2E-24 | Empty workspace with no projects → CTA rendering | Journey 1 | Newly created workspace |

### 10.4 Suggested Test Data

| Entity | Attributes | Purpose |
|--------|-----------|---------|
| `test-user-new@bunkai.qa` | No workspace, no projects | Onboarding flow (Journey 1) |
| `test-user-viewer@bunkai.qa` | Viewer role on "Demo Workspace" | Authorization: read-only checks |
| `test-user-member@bunkai.qa` | Member role on "Demo Workspace" | ATC CRUD + PAT flows |
| `test-user-admin@bunkai.qa` | Admin role on "Demo Workspace" | Invite issuance + member management |
| `test-user-owner@bunkai.qa` | Owner role on "Demo Workspace" | Workspace deletion + full permissions |
| `test-user-cli@bunkai.qa` | Member role + 2 active PATs | PAT mint, use, revoke (Journey 4) |
| `test-user-headless@bunkai.qa` | Password auth enabled | Headless signin/signup (Journey 5) |
| Demo Workspace | Slug: `demo-workspace`, 1 project, 3 modules, 5 ATCs | ATC authoring baseline (Journey 2) |
| Test Project | Slug: `test-project`, inside Demo Workspace | ATC CRUD context |
| Module Tree | `auth` → `login`, `auth` → `signup`, `api` → `tokens` | Module navigation testing |
| Valid Invite Token | 7-day TTL, member role, for Demo Workspace | Invite accept flow (Journey 3) |
| Expired Invite Token | TTL=0, for Demo Workspace | Error path testing |
| Revoked PAT | Status=revoked, belongs to test-user-cli | PAT revocation testing |
