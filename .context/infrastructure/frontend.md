# Frontend Architecture — Bunkai TMS

> Source: `upex-bunkai-tms` (Next.js 15 App Router)
> Generated: 2026-07-16

---

## 1. Build Configuration

| Property | Value |
|---|---|
| Framework | Next.js 15 (App Router) |
| Language | TypeScript 5.9+ (strict mode) |
| Bundler | Webpack (default — no Turbopack config detected) |
| Output mode | SSR (Server Components + Server Actions + API Routes) |
| Runtime | Node.js (Vercel deployment target) |
| Package manager | Bun (package.json scripts use `bun run`) |
| Linting | ESLint (`@antfu/eslint-config` v4) |
| Formatting | Prettier |
| Pre-commit | Husky + lint-staged |
| Type checking | `tsc --noEmit` |
| Build script | `bun run build` → `next build` |
| Dev script | `bun run dev` → `next dev` |
| Repo quality gate | `bun run repo:check` (format + lint + types + vars + skills) |

---

## 2. Framework Config

**File**: `next.config.ts`

```ts
const config: NextConfig = {
  reactStrictMode: true,
  outputFileTracingRoot: path.resolve(import.meta.dirname),
  typedRoutes: true,
  images: {
    remotePatterns: [],          // no external image domains configured
  },
};
```

Key observations:
- `reactStrictMode: true` — double-mounts in dev to surface side-effect bugs.
- `typedRoutes: true` — experimental Next.js feature enabling type-safe `<Link>` and `router.push()` (no string literals for routes).
- `images.remotePatterns` empty — no external image optimization; all images served from `public/` or inline.
- No `headers()`, `redirects()`, CSP, or custom Webpack config in next.config.ts.
- No `experimental.turbo` — no Turbopack config, falling through to default Webpack bundler.

**TypeScript path aliases** (`tsconfig.json`):

| Alias | Resolves to |
|---|---|
| `@/*` | `./*` (project root) |
| `@app/*` | `./app/*` |
| `@components/*` | `./components/*` |
| `@lib/*` | `./lib/*` |

---

## 3. Styling Architecture

**Stack**: Tailwind CSS 3 → PostCSS → Autoprefixer → CSS custom properties (design tokens)

### 3.1 Token System

All colors, radii, shadows, and fonts are defined as CSS custom properties in `:root` (`app/globals.css`). Tailwind references these via `var(--token)` in `tailwind.config.ts`. No hardcoded color values in components.

**Surface scale** (dark, warm-cool neutral):
```
--bg-0: #0a0b0d   ← root background (darkest)
--bg-1: #101216
--bg-2: #14171c   ← card default
--bg-3: #1a1e25   ← popover, secondary
--bg-4: #232830
--bg-5: #2d333c   ← lightest surface
```

**Foreground tiers**:
```
--fg-0: #f1f3f5   ← highest emphasis
--fg-1: #d4d8de   ← body text
--fg-2: #9aa1ab   ← muted/secondary
--fg-3: #6b727c   ← tertiary hints
--fg-4: #4a5057   ← disabled/placeholder
```

**Accent**: Vermillion (`#d9543f`) with hi/glow/soft variants.

**Signal palette** (5 status colors): `--pass` (#2fb673), `--fail` (#e5484d), `--blocked` (#e8a838), `--skipped` (#8a91a0), `--running` (#4f8cf7). Each has a matching `-bg` low-opacity background variant.

**Layer chips** (3 test layers): `--layer-ui` (#8b6df0), `--layer-api` (#4f8cf7), `--layer-unit` (#2fb673).

### 3.2 Typography

Tailwind sizes use a compact scale optimized for dense data UIs:

| Token | Size | Line height |
|---|---|---|
| `text-2xs` | 10.5px | 1.3 |
| `text-xs` | 11px | 1.35 |
| `text-sm` | 12px | 1.4 |
| `text-base` | 13px | 1.45 |
| `text-md` | 14px | 1.45 |
| `text-lg` | 16px | 1.4 |
| `text-xl` | 18px | 1.3 |
| `text-2xl` | 22px | 1.25 |

Root body: 13px / 1.45 line-height with Inter font-feature-settings `cv11` + `ss01`.

### 3.3 Component Library

**shadcn/ui** (Radix primitives, manually copied — not via `shadcn` CLI dependency):

| Component | File | Radix primitive |
|---|---|---|
| Badge | `components/ui/badge.tsx` | — (pure Tailwind + CVA) |
| Button | `components/ui/button.tsx` | — (native button + CVA variants) |
| Card | `components/ui/card.tsx` | — (pure Tailwind) |
| Input | `components/ui/input.tsx` | — (native input) |
| Label | `components/ui/label.tsx` | — (native label) |
| Tabs | `components/ui/tabs.tsx` | `@radix-ui/react-tabs` |

Additional Radix primitives used directly: Dialog, DropdownMenu, Tooltip.

### 3.4 Utility Components (CSS classes in `globals.css`)

| Class | Usage |
|---|---|
| `.dot` | 8px status indicator with `data-status` variant colors |
| `.kbd` | Keyboard shortcut hint (⌘S, N, etc.) |
| `.layer-chip` | UI/API/Unit pill with `data-layer` variant |
| `.status-chip` | Pass/Fail/Blocked/Skipped/Running label with `data-status` variant |

### 3.5 Animations

- `motion-safe` pattern: `@media (prefers-reduced-motion: reduce)` disables all transitions/animations.
- Custom: `transition-token` (120ms `cubic-bezier(0.2, 0.8, 0.2, 1)`), `animate-status-pulse`, `animate-caret-blink`.
- No third-party animation library (Framer Motion not in dependencies).

---

## 4. Client Environment Variables

All prefixed `NEXT_PUBLIC_*` for static inlining at build time:

| Variable | Purpose | Used by |
|---|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase project URL | Browser client, server client, middleware |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase anon (public) key | Browser client, server client, middleware |
| `NEXT_PUBLIC_APP_URL` | App canonical URL for auth redirects | Magic link email redirects |

Server-only secrets (`SUPABASE_SERVICE_ROLE_KEY`) are accessed via `@lib/env` which imports `server-only` — never leaked to client bundle. Browser client (`lib/supabase/client.ts`) accesses `NEXT_PUBLIC_*` via `process.env` directly (statically inlined by Next.js), explicitly avoiding `@lib/env` import.

---

## 5. Font Loading Strategy

All fonts loaded via `next/font/google` in root `app/layout.tsx` with `display: 'swap'` and CSS variable injection:

| Font | Variable | Weight | Usage |
|---|---|---|---|
| Inter | `--font-inter` | 400–700 (variable) | Body, UI, data tables |
| JetBrains Mono | `--font-jetbrains-mono` | 400–700 (variable) | Code, ATC IDs, keyboard hints, monospace labels |
| Noto Serif JP | `--font-noto-serif-jp` | 600, 700 | Wordmark "分解" kanji brand mark |

Tailwind font families reference CSS variables:
- `font-sans` → `var(--font-sans)` (resolves to `--font-inter` + system fallback)
- `font-mono` → `var(--font-mono)` (resolves to `--font-jetbrains-mono` + monospace fallback)
- `font-jp` → `var(--font-jp)` (resolves to `--font-noto-serif-jp` + serif fallback)

Root `<html>` tag receives all three CSS variable classes. `display: 'swap'` ensures text is visible immediately with fallback font while custom fonts load. No `preload: false` or `adjustFontFallback` overrides.

---

## 6. Static Assets

**`public/` directory**:

| Asset | Description |
|---|---|
| `openapi.json` | Generated OpenAPI 3.1 specification (served at `/api/openapi` and consumed by Scalar UI at `/api/docs`) |

No favicon, robots.txt, sitemap.xml, or manifest.json detected in `public/`. The `<head>` in root `layout.tsx` sets only `title` and `description` metadata — no Open Graph, Twitter card, or structured data.

---

## 7. Code Splitting Strategy

### 7.1 Dynamic Imports

Used via `next/dynamic` for heavy client-side components:

| Component | Split trigger | SSR | Loading state |
|---|---|---|---|
| `StepEditor` (Monaco editor wrapper) | `dynamic(() => import(...), { ssr: false })` | Disabled | Skeleton placeholder ("Loading Monaco editor…") |
| `cmdk` CommandPalette | Implicit via `dynamic()` in Sidebar | Disabled | — |

### 7.2 Route-Based Splitting

App Router performs automatic per-route code splitting. Each `page.tsx` is a separate chunk. Layouts shared across routes in the same segment are loaded once and persist across navigations.

### 7.3 No Manual Splitting

No `React.lazy()` usage outside `next/dynamic`. No manual chunk naming via `webpackChunkName` comments. No bundle analyzer configured.

---

## 8. Routing Architecture

### 8.1 Route Structure

```
app/
├── layout.tsx                    ← Root layout (fonts, Toaster, <html>)
├── page.tsx                      ← Redirect to /projects
├── globals.css                   ← Design tokens + Tailwind directives
│
├── (auth)/                       ← Route group — no layout wrapping
│   └── login/
│       ├── page.tsx              ← Magic link login form
│       └── magic-link-form.tsx   ← Client component: email input + submit
│
├── (app)/                        ← Route group — wrapped by AuthProvider
│   ├── layout.tsx                ← AuthProvider + flex container
│   ├── projects/
│   │   ├── page.tsx              ← Server Component: redirect logic (memberships → projects → first project)
│   │   └── [projectSlug]/
│   │       ├── page.tsx          ← Server Component: project dashboard (Sidebar + Topbar + AtcTable)
│   │       └── atcs/[atcId]/
│   │           └── page.tsx      ← Server Component: ATC editor (fetches ATC + steps + assertions + ACs)
│   ├── onboarding/
│   │   ├── page.tsx              ← First-time workspace creation
│   │   └── onboarding-form.tsx   ← Client component: workspace form
│   └── workspaces/[id]/members/
│       ├── page.tsx              ← Server Component: member management
│       └── members-client.tsx    ← Client component: invite form + member list
│
├── auth/                         ← Auth callback handler (Supabase OTP)
│   └── callback/
│       └── route.ts              ← Route handler: exchanges token → sets session → redirects
│
├── api/                          ← API routes (see backend.md)
│   ├── docs/page.tsx             ← Scalar UI reference (serves OpenAPI spec)
│   ├── openapi/route.ts          ← Dynamic OpenAPI spec endpoint
│   └── v1/                       ← REST API (health, auth, me, workspaces, invites, tokens)
│
├── invites/accept/
│   ├── page.tsx                  ← Server Component: invitation acceptance
│   └── accept-client.tsx         ← Client component: accept / decline buttons
│
├── design-tokens/
│   └── page.tsx                  ← Design token reference page
│
└── qa/
    ├── page.tsx                  ← QA documentation shell
    └── _components/              ← QA-specific UI components (ArchDiagram, AuthMethods, CodeBlock, EnvSetup, QaShell, Toc, TwoWayTabs)
```

### 8.2 Route Groups

| Group | Layout wrapper | Purpose |
|---|---|---|
| `(auth)` | None (inherits root layout only) | Login page — no AuthProvider, no sidebar/topbar chrome |
| `(app)` | `AuthProvider` + flex container | All authenticated pages — AuthProvider wraps children, no chrome injected at layout level (Sidebar/Topbar rendered per-page) |

### 8.3 Middleware

**File**: `middleware.ts` — runs on every matched request via `config.matcher`.

Protection logic:
- `PROTECTED_PREFIXES`: `/projects`, `/onboarding`
- `PUBLIC_PREFIXES`: `/login`, `/auth`, `/api/auth`
- Unauthenticated request to protected route → redirect to `/login?next=<path>`
- Creates Supabase server client to call `getUser()` — refreshes session cookies on every request
- Cookie write-back uses try/catch: Server Components can't write cookies (silently skipped), Route Handlers/Server Actions can

Matcher excludes: `_next/static`, `_next/image`, `favicon.ico`, and any file with extension (static assets).

### 8.4 Typed Routes

`typedRoutes: true` in next.config.ts enables compile-time route validation. `Link href` and `router.push()` accept only valid route paths — no string literals for dynamic segments.

---

## 9. State Management Architecture

### 9.1 Server State

Direct Supabase queries in Server Components (no state management library). Data fetched during render, passed as props to Client Components. Pattern:

```tsx
// Server Component
const supabase = await createClient();
const { data } = await supabase.from('projects').select('*');
return <ClientComponent projects={data} />;
```

Server Actions (`'use server'`) handle mutations (ATC save, workspace creation). Client components call Server Actions via `startTransition` + `router.refresh()` to re-render server components with fresh data.

### 9.2 Client State

| Mechanism | Scope | Data |
|---|---|---|
| React Context (`AuthContext`) | All `(app)` routes via `AuthProvider` in `(app)/layout.tsx` | `user`, `session`, `loading`, `signInWithMagicLink()`, `signOut()` |
| `useState` / `useReducer` | Per-component | Form state, UI state (selected tab, expanded nodes, etc.) |
| URL search params | Route-level | Pagination, filters, sort (not yet implemented in MVP) |
| DB-persisted view state | Cross-session | `user_view_state` table — JSONB `view_data` per user/project/view_kind |

### 9.3 No External State Library

No Redux, Zustand, Jotai, or Recoil. React Context is the only cross-component state mechanism. Supabase Realtime is listed as a dependency but no Realtime subscriptions found in components.

---

## 10. Data Fetching Architecture

### 10.1 Server Components (default pattern)

Uses `@lib/supabase/server`:
- `createServerClient` from `@supabase/ssr`
- Reads cookies via `next/headers` `cookies()`
- Auth: `getUser()` cookie-based session
- RLS-enforced queries — user identity from session JWT
- Data fetched during SSR render, serialized into RSC payload

### 10.2 Client Components

Uses `@lib/supabase/client`:
- `createBrowserClient` from `@supabase/ssr`
- Singleton pattern (per-tab cache) to prevent multiple GoTrueClient instances on React strict-mode double-mount
- Auth: `getSession()`, `onAuthStateChange()` subscription
- Used for: AuthProvider session management, real-time auth state sync

### 10.3 Admin Operations

Uses `@lib/supabase/admin`:
- Direct `createClient` from `@supabase/supabase-js` (not `@supabase/ssr`)
- `service_role` key — bypasses RLS
- `server-only` import guard
- Auth config: `persistSession: false`, `autoRefreshToken: false`
- Used for: Server Actions that need elevated privileges (e.g., workspace creation, invite acceptance)

### 10.4 No Data-Fetching Library

No TanStack Query (React Query), SWR, or Apollo. All data fetching is direct Supabase JS client calls. No deduplication, caching, or stale-while-revalidate beyond Next.js built-in `fetch` memoization (which does NOT apply to Supabase client calls — each `createClient()` call hits the network).

---

## 11. Auth Client Integration

**Provider**: Supabase Auth (GoTrue) via `@supabase/ssr` v0.10.3

### 11.1 Auth Flow

1. User enters email on `/login` → Client calls `signInWithOtp({ email, options: { emailRedirectTo } })`
2. Supabase sends magic link email
3. User clicks link → `/auth/callback?token_hash=...` → Route Handler exchanges token → sets session cookie → redirects to `/projects`
4. Middleware refreshes session on every request
5. AuthProvider in `(app)/layout.tsx` subscribes to `onAuthStateChange` for real-time session updates

### 11.2 Auth Providers

| Provider | File | Role |
|---|---|---|
| Server client | `lib/supabase/server.ts` | SSR data fetching, RLS queries, cookie read/write via `next/headers` |
| Browser client | `lib/supabase/client.ts` | AuthProvider session management, magic link sign-in, sign-out |
| Admin client | `lib/supabase/admin.ts` | Server Actions needing service_role (bypasses RLS) |
| Middleware client | `middleware.ts` (inline) | Session refresh on every request, route protection |

### 11.3 Session Persistence

- Cookie-based (Supabase `sb-*-auth-token` cookies)
- Browser client: `createBrowserClient` handles cookie storage via `@supabase/ssr`
- Server client: reads cookies from request, writes back via `setAll` callback
- Middleware: dual cookie write (request object + response object) to ensure downstream handlers see refreshed session

### 11.4 Auth State in Components

`useAuth()` hook from `AuthContext`:
- `user: User | null` — Supabase user object
- `session: Session | null` — full session with access token
- `loading: boolean` — true during initial session fetch
- `signInWithMagicLink(email, redirectTo?)` — sends OTP
- `signOut()` — clears session

Protected pages guard via Server Component `getUser()` check + `redirect()` (not via `useAuth()` client-side check alone).

---

## 12. Component Inventory

### 12.1 Layout Components

| Component | File | Type | Description |
|---|---|---|---|
| `Sidebar` | `components/layout/Sidebar.tsx` | Client | Left nav: project tree (modules → stories → ACs), collapsible |
| `Topbar` | `components/layout/Topbar.tsx` | Server (props) | Top bar: breadcrumbs, workspace switcher, command palette, action buttons |
| `WorkspaceSwitcher` | `components/layout/WorkspaceSwitcher.tsx` | Client | Dropdown to switch active workspace |
| `CommandPalette` | `components/layout/CommandPalette.tsx` | Client | `⌘K` command palette via `cmdk` |
| `Wordmark` | `components/layout/Wordmark.tsx` | Server | "分解" kanji brand mark with Noto Serif JP |
| `Breadcrumb` | `components/layout/Topbar.tsx` (export) | Server | Breadcrumb nav with `/` separators |

### 12.2 ATC Editing Components

| Component | File | Type | Description |
|---|---|---|---|
| `AtcEditor` | `components/atcs/AtcEditor.tsx` | Client | Full ATC edit form: title, layer picker, steps (Monaco), assertions (Monaco), tags, anchoring panel |
| `AtcTable` | `components/atcs/AtcTable.tsx` | Client | TanStack Table rendering ATC rows with columns: ID, Title, Layer, Module, Status, Tags |
| `StepEditor` | `components/atcs/StepEditor.tsx` | Client (lazy) | Monaco editor wrapper, dynamically imported with `ssr: false` |
| `AnchoringPanel` | `components/atcs/AnchoringPanel.tsx` | Client | Story + AC tree selector for traceability binding |

### 12.3 UI Primitives

| Component | Variants (CVA) |
|---|---|
| `Badge` | `variant`: default, secondary, destructive, outline |
| `Button` | `variant`: default, primary, destructive, outline, ghost, link; `size`: default, sm, lg, icon |
| `Card` | Header, title, description, content, footer sub-components |
| `Input` | Standard text input |
| `Label` | Standard form label |
| `Tabs` | Radix tabs: Tabs, TabsList, TabsTrigger, TabsContent |

### 12.4 QA Page Components

| Component | File | Description |
|---|---|---|
| `ArchDiagram` | `app/qa/_components/ArchDiagram.tsx` | Architecture diagram renderer (testing stack overview) |
| `AuthMethods` | `app/qa/_components/AuthMethods.tsx` | Auth method documentation |
| `CodeBlock` | `app/qa/_components/CodeBlock.tsx` | Syntax-highlighted code blocks |
| `EnvSetup` | `app/qa/_components/EnvSetup.tsx` | Environment setup instructions |
| `QaShell` | `app/qa/_components/QaShell.tsx` | QA page layout shell |
| `Toc` | `app/qa/_components/Toc.tsx` | Table of contents navigation |
| `TwoWayTabs` | `app/qa/_components/TwoWayTabs.tsx` | Dual tab interface |

### 12.5 Auth Components

| Component | File | Type | Description |
|---|---|---|---|
| `AuthProvider` | `components/providers/auth-context.tsx` | Client | React Context provider: session state, sign-in, sign-out |
| `useAuth` | `components/providers/auth-context.tsx` | Client (hook) | Access auth state and methods |
| `MagicLinkForm` | `app/(auth)/login/magic-link-form.tsx` | Client | Email input + "Send Magic Link" button |

### 12.6 Missing Components

- No `ErrorBoundary` component (Next.js `error.tsx` not implemented per route)
- No `Loading` skeleton components (Next.js `loading.tsx` not implemented per route)
- No empty state components (inline JSX in pages)

---

## 13. Test IDs Strategy

**Status**: No `data-testid` attributes found in any component.

This is a discovery gap for E2E testing. Current selector options for Playwright:

| Selector type | Availability | Risk |
|---|---|---|
| `data-testid` | None | — |
| Role + accessible name | Partial — shadcn/ui components have implicit roles; custom components lack ARIA labels | Brittle on copy changes |
| CSS class | Available — component classes follow consistent naming | Brittle on style refactors |
| Text content | Available — English strings in components | Brittle on copy changes, i18n future risk |

**Recommendation for test automation**: Add `data-testid` attributes to interactive elements (buttons, inputs, table rows, sidebar items) as the E2E test suite is built. Focus on:
- ATC table rows (`data-testid="atc-row-{atcId}"`)
- Action buttons (`data-testid="new-atc-button"`, `data-testid="save-atc-button"`)
- Form fields (`data-testid="atc-title-input"`)
- Navigation items (`data-testid="sidebar-module-{moduleId}"`)
- Status indicators (`data-testid="atc-status-{atcId}"`)

---

## 14. Performance Configuration

### 14.1 What's Configured

- `next/font` with `display: 'swap'` — no layout shift from font loading
- `next/dynamic` with `ssr: false` — Monaco editor excluded from server bundle
- App Router automatic code splitting — per-route chunks
- No large dependency bundles beyond Monaco editor (lazy-loaded)

### 14.2 What's NOT Configured

- No bundle analyzer (`@next/bundle-analyzer` not in devDependencies)
- No Core Web Vitals measurement (no `useReportWebVitals`, no `web-vitals` package)
- No Lighthouse CI config
- No image optimization domains configured
- No `experimental.optimizeCss` or `experimental.scrollRestoration`
- No performance budgets
- No CDN/Cache-Control headers for static assets
- No Suspense boundaries for streaming/partial rendering

### 14.3 Known Performance Characteristics

| Risk | Detail |
|---|---|
| Monaco editor | Lazy-loaded but ~1.5MB chunk on first ATC edit page visit |
| No data caching | Every Supabase `select()` is a fresh network call — no client-side cache, no SWR dedup |
| No pagination | `AtcTable` receives ALL ATCs for a project — could be hundreds |
| Repeated queries | Project page and ATC editor page both fetch modules + stories independently |

---

## 15. Discovery Gaps

| # | Gap | Impact |
|---|---|---|
| 1 | No `data-testid` attributes | E2E tests must rely on fragile role/text/class selectors |
| 2 | No `error.tsx` boundaries per route | Server errors bubble to root with generic Next.js error UI — hard to test error states |
| 3 | No `loading.tsx` skeletons per route | No loading states during SSR — user sees blank page until data resolves |
| 4 | No bundle analyzer | Can't quantify chunk sizes or identify optimization targets |
| 5 | No Core Web Vitals monitoring | Can't establish performance baselines or detect regressions |
| 6 | No Open Graph / Twitter card metadata | Social sharing renders generic previews |
| 7 | No CSP / security headers in next.config.ts | Relies on Vercel defaults or Supabase headers |
| 8 | No favicon in `public/` | Browser tab shows default Next.js icon or nothing |
| 9 | No Realtime subscriptions implemented | Listed as dependency but no usage found — potential future feature |
| 10 | No pagination on ATC table | All rows loaded at once — will degrade with large projects |
| 11 | `(app)/layout.tsx` does not render Sidebar/Topbar | Each page must render its own chrome — inconsistent layout pattern |
| 12 | No API rate limiting in client | Client-side retry logic absent — network errors surface as raw exceptions |

---

## 16. QA Relevance

### 16.1 UI Testing Surface

The application has a manageable UI testing surface for MVP:

- **Login page**: 1 form, 1 input, 1 button, 1 error state
- **Onboarding page**: 1 form, multiple inputs, validation states
- **Projects index**: Redirect logic (no visible UI in most cases), empty state
- **Project dashboard**: Sidebar tree, Topbar with buttons, AtcTable with rows
- **ATC editor**: Monaco editor (2 instances), layer picker, tag input, anchoring panel, save button
- **Members page**: Invite form, member list
- **Invite acceptance**: Accept/decline buttons
- **QA documentation pages**: Static content with interactive tabs

### 16.2 Selector Strategy Needed

Without `data-testid`, the automation strategy must define a selector contract before writing tests. Options ranked by stability:

1. **Add `data-testid`** (preferred) — add test IDs as tests are written, following KATA inline-locator rule
2. **Role + accessible name** — works for standard shadcn/ui components (Button, Input, Tabs), requires ARIA labels on custom components
3. **CSS class `cn()` pattern** — Bunkai uses consistent Tailwind classes; possible to target `button[variant="primary"]` etc.
4. **Text content** — fragile; copy changes will break tests

### 16.3 Auth State for Tests

Auth in tests requires one of:
- **Magic link flow** (real email — requires Resend, not active in MVP)
- **Direct session injection** — set `sb-*-auth-token` cookies in test browser context (preferred for E2E)
- **Supabase `service_role` token** — bypass auth entirely (preferred for API tests)
- **Test user seeding** — create a test user via admin client, sign in programmatically

### 16.4 Environment URLs for Testing

| Environment | URL |
|---|---|
| Local | `http://localhost:3000` |
| Staging | `https://staging-upexbunkai.vercel.app` |
| Production | `https://upexbunkai.vercel.app` |

### 16.5 Pages Requiring Test Coverage

| Priority | Page | Reason |
|---|---|---|
| P0 | Login → `/login` | Auth gateway — broken login blocks all other testing |
| P0 | Project dashboard → `/projects/[slug]` | Core user workflow — ATC table, sidebar navigation |
| P1 | ATC editor → `/projects/[slug]/atcs/[id]` | Primary data entry surface — Monaco editor, anchoring |
| P1 | Onboarding → `/onboarding` | First-time user flow — workspace creation |
| P2 | Members → `/workspaces/[id]/members` | Workspace management |
| P2 | Invite acceptance → `/invites/accept` | Invitation flow |
| P3 | QA pages → `/qa` | Static content — low risk |
| P3 | Design tokens → `/design-tokens` | Reference page — informational |
