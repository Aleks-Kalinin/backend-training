# Feature: Frontend Foundation

## 1. Overview

- **Purpose:** Define the shared base of the frontend application: stack, folder structure, API client, session handling, routing and access control, layouts, theming, accessibility and testing conventions. Every other frontend spec builds on this one.
- **Location:** `frontend/` in the monorepo root, next to `backend/` (see [08-tooling-ci](../08-tooling-ci/spec.md)).
- **Backend dependencies:** [specs/14-current-user](../../specs/14-current-user/spec.md), [specs/18-api-contract-fixes](../../specs/18-api-contract-fixes/spec.md).

## 2. Stack

| Concern | Choice |
|---|---|
| Build / dev server | Vite |
| UI | React 19 + TypeScript (strict) |
| Styling / components | Tailwind CSS v4 + shadcn/ui (Radix-based) |
| Routing | TanStack Router, file-based routes, typed params and search params |
| Server state | TanStack Query |
| Client state | Zustand (UI and session state only; never caches API data) |
| Forms / validation | React Hook Form + Zod (shadcn `Form`) |
| API client | Orval, generated from the backend's `/docs-json` (fetch client + TanStack Query hooks) |
| Tables | TanStack Table (shadcn `DataTable`) |
| Notifications | Sonner (shadcn `Sonner`) |
| Icons | lucide-react |
| Unit / component tests | Vitest + React Testing Library + user-event + MSW |
| E2E tests | Playwright |

## 3. Folder Structure

Modular (feature-based) structure with enforced import direction.

```
frontend/
├─ src/
│  ├─ app/
│  │  ├─ providers/        # QueryClientProvider, RouterProvider, ThemeProvider, Toaster
│  │  ├─ layouts/          # AppLayout (header, nav, theme toggle), AuthLayout
│  │  ├─ guards/           # requireAuth, requireGuest, requirePermission (route beforeLoad helpers)
│  │  └─ main.tsx
│  ├─ routes/              # TanStack Router file routes (thin: params, guards, composition)
│  │  ├─ __root.tsx
│  │  ├─ _auth/login.tsx, _auth/signup.tsx
│  │  ├─ _app/convert.tsx, _app/history.tsx, _app/profile.tsx
│  │  └─ _app/admin/users/index.tsx, users/$userId.tsx, rbac.tsx, settings.tsx
│  ├─ features/
│  │  ├─ auth/  profile/  conversion/  history/  users/  rbac/  settings/
│  │  │  ├─ api/           # query/mutation hooks wrapping the generated client, query keys
│  │  │  ├─ components/
│  │  │  ├─ hooks/  stores/  schemas/  lib/
│  │  │  └─ index.ts       # public API of the feature
│  ├─ shared/
│  │  ├─ ui/               # shadcn components (components.json aliases point here)
│  │  ├─ api/
│  │  │  ├─ http.ts        # fetch wrapper (credentials, refresh, error normalization)
│  │  │  └─ generated/     # Orval output, never edited by hand, excluded from lint
│  │  ├─ lib/  hooks/  config/
│  └─ test/                # MSW handlers, render helpers, test setup
├─ e2e/                    # Playwright tests, fixtures, page objects
├─ orval.config.ts
└─ vite.config.ts
```

**Import rules** (enforced by `eslint-plugin-boundaries`, see [08-tooling-ci](../08-tooling-ci/spec.md)):

1. `routes` → `features` → `shared`. `app` may import from all. Nothing imports from `routes` or `app` except `app`.
2. A feature never imports another feature. Routes compose features (for example the admin user detail route uses `users` and `history`).
3. Code outside a feature imports only from its `index.ts`.
4. Only `shared/api` and `features/*/api` import from `shared/api/generated`.

## 4. API Client

### 4.1 Base URL and Dev Proxy

- All requests use the relative base path `/api/v1`.
- In development, Vite proxies `/api` to `VITE_API_PROXY_TARGET` (default `http://localhost:3007`). The browser sees one origin, so cookies work without cross-site settings.
- Production hosting is not decided yet; the base path stays relative so either a reverse proxy or the backend can serve the app.

### 4.2 Code Generation

- `npm run api:generate` runs Orval against `VITE_OPENAPI_URL` (default `http://localhost:3007/docs-json`) and writes to `src/shared/api/generated`.
- Orval uses the custom `http` mutator from `shared/api/http.ts`.
- Generated files are committed, so CI and other developers do not need a running backend to build. CI checks that they are up to date when the backend contract changes (see 08).

### 4.3 HTTP Wrapper (`shared/api/http.ts`)

1. Sends every request with `credentials: 'include'`.
2. On `401` from any endpoint except `/auth/login*`, `/auth/signup*` and `/auth/refresh`: calls `POST /auth/refresh` **once**, shared by all concurrent requests (single in-flight promise), then retries the original request once.
3. If refresh fails: clears the session store, clears the query cache, and redirects to `/login?redirect=<current path>`.
4. Normalizes errors into `ApiError { status: number; message: string; fieldErrors?: string[] }`. The backend's `message` may be a string or array ([specs/18](../../specs/18-api-contract-fixes/spec.md), 2.7).
5. Exposes the HTTP status for flows that branch on success codes (`200` vs `202` on login and sign-up).

## 5. Session & Access Control

### 5.1 Session Store (Zustand, `features/auth`)

- State: `status: 'unknown' | 'authenticated' | 'anonymous'`, `user: CurrentUser | null` (from `GET /auth/me`).
- The current user is fetched with TanStack Query (`['auth', 'me']`) and mirrored into the store for synchronous use in route guards.
- On app start, `__root.tsx` loads `/auth/me` before rendering protected routes. While `status` is `unknown`, a full-page loading state is shown.
- After login, logout, role change or profile change affecting the current user, invalidate `['auth', 'me']`.

### 5.2 Permissions

- `usePermission('users:update')` and `<Can permission="...">` read `user.permissions` from `/auth/me`. Admin UI is decided by **permissions**, not by the role name.
- `isAdmin` helper = has `users:list`. Used only to show the Admin navigation group.
- Permission checks in the UI are hints; the backend always enforces access.

### 5.3 Route Guards (TanStack Router `beforeLoad`)

| Guard | Behaviour |
|---|---|
| `requireGuest` | Logged-in users are redirected to `/convert`. Used by `/login`, `/signup`. |
| `requireAuth` | Anonymous users are redirected to `/login?redirect=...`. Used by the `_app` layout. |
| `requirePermission(p)` | Users without `p` see a 403 page ("You don't have access to this page") with a link to `/convert`. |

### 5.4 Route Map

| Route | Guard | Spec |
|---|---|---|
| `/` | redirects to `/convert` or `/login` | — |
| `/login`, `/signup` | guest | [01-auth](../01-auth/spec.md) |
| `/convert` (landing page after login) | auth | [03-conversion](../03-conversion/spec.md) |
| `/history` | auth | [04-history](../04-history/spec.md) |
| `/profile` | auth | [02-profile](../02-profile/spec.md) |
| `/admin/users` | `users:list` | [05-admin-users](../05-admin-users/spec.md) |
| `/admin/users/$userId` | `users:read` | [05-admin-users](../05-admin-users/spec.md) |
| `/admin/rbac` | `roles:read` | [06-admin-rbac](../06-admin-rbac/spec.md) |
| `/admin/settings` | `settings:read` | [07-admin-settings](../07-admin-settings/spec.md) |
| `*` | — | 404 page |

Viewing other users' profiles as a regular user is out of scope for now.

## 6. Layouts

### 6.1 AppLayout (authenticated)

- **Header:** app name (link to `/convert`), main navigation (Convert, History), Admin group (Users, Roles & permissions, Settings; shown only to admins, each item only with its permission), theme toggle, user menu (avatar + email, links to Profile, Log out).
- **Mobile (< `md`):** navigation collapses into a shadcn `Sheet` opened by a menu button.
- **Content:** max-width container, page title (`<h1>`) per page, `document.title` updated per route.

### 6.2 AuthLayout

- Centred card, app name, theme toggle. Used by login and sign-up.

## 7. Theming

- Light and dark themes using shadcn CSS variables, plus a "System" option. Default: System.
- Toggle in the header (and in AuthLayout): a dropdown with Light / Dark / System.
- Choice stored in `localStorage` (`theme`), applied before first paint by an inline script in `index.html` to avoid a flash.

## 8. Shared UX Conventions

- **Loading:** skeletons for page content; buttons show a spinner and are disabled while their mutation runs.
- **Errors:** field errors under inputs (from Zod or from backend `400`); other errors as Sonner toasts with the backend `message`; route-level error boundary with "Try again".
- **Success:** a short toast for mutations ("Avatar updated").
- **Destructive actions:** shadcn `AlertDialog` confirmation, destructive button variant.
- **Disabled actions:** a disabled button that explains why uses a `Tooltip`. Because disabled buttons do not receive pointer or focus events, wrap them in a focusable `span` with `tabIndex={0}` and `aria-describedby` pointing to the reason.
- **Rate limits (`429`):** toast "Too many attempts. Please wait and try again."
- **Dates:** shown in the user's locale and time zone (`Intl.DateTimeFormat`); exact timestamp in a tooltip.
- **File sizes:** human-readable (KB / MB).

## 9. Responsiveness & Accessibility

- Desktop-first, usable from 360 px wide. Tables scroll horizontally inside their container or collapse less important columns on small screens; the page itself never scrolls horizontally.
- Target WCAG 2.2 AA: keyboard access to everything, visible focus, labelled inputs, colour contrast in both themes, `aria-live` regions for async status (upload progress, conversion result), focus moved to the page heading on route change.
- Linting with `eslint-plugin-jsx-a11y`; Playwright smoke tests run `@axe-core/playwright` on each main page in both themes.

## 10. Testing Conventions

- **Unit / component (Vitest):** test files next to code (`*.test.tsx`). Render through `renderWithProviders` (QueryClient, Router memory history, Theme). Mock the network with MSW handlers in `src/test/handlers`, built from the generated types.
- **E2E (Playwright):** in `frontend/e2e`, against the real backend in the e2e profile ([specs/19](../../specs/19-test-infrastructure/spec.md)). Use the seeded accounts and read OTP codes from Mailpit. Chromium on every PR; Firefox and WebKit in the nightly or main-branch run (see 08).
- Each feature spec lists its required test cases.

## 11. Acceptance Criteria

1. The app builds with `npm run build` and starts with `npm run dev`, proxying `/api` to the backend.
2. The generated client compiles with no `unknown` response types for endpoints the app uses.
3. An expired access token is refreshed transparently once, concurrent requests share one refresh, and a failed refresh redirects to `/login` keeping the target path.
4. Route guards redirect guests, logged-in users and users without permission as described in 5.3.
5. Admin navigation is visible only to users with the relevant permissions.
6. Theme can be switched between Light, Dark and System, persists across reloads, and does not flash on load.
7. All pages work at 360 px width without horizontal page scrolling.
8. Axe checks report no serious or critical violations on main pages.
9. Import-boundary lint rules fail the build when a feature imports another feature.
