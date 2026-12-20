# Frontend Guide (wayshare-fe)

> Written 2026-12-20 from the code; `PROJECT_CONTEXT.md` wins on anything specified there. Read from `master@1dd5db3`. Verified locally with Node 22: `npm ci`, `npm run build`
> (14 routes), `typecheck` and `lint` clean after the build generates route types, `format:check`
> clean. `npm run typecheck` fails on a fresh clone until `next build` or `next typegen` has
> generated `PageProps`/`LayoutProps`.

## 1. Stack

Next.js 16.3.8 App Router · React 19.2.8 · TypeScript ~6.0 strict · Tailwind CSS v4 (tokens in
`app/globals.css`, `@theme inline`) · TanStack Query 5 · React Hook Form 7 + `@hookform/resolvers`
· Zod 4 · axios 1.20 · clsx + tailwind-merge (`lib/cn.ts`) · fonts Archivo + IBM Plex Mono via
`next/font/google`. No state library beyond TanStack Query and one React context (modals).

## 2. Routes

| Route | File | Access | Renders |
|---|---|---|---|
| `/` | `app/page.tsx` | signed in | `HomePage` placeholder ("Your trips and bookings will appear here") |
| `/profile` | `app/profile/page.tsx` | signed in | `ProfileSummary` + `SecurityPanel` |
| `/login` | `app/(auth)/login/page.tsx` | guest only | `LoginPage`; reads `?reason=` and `?next=` |
| `/register` | `app/(auth)/register/page.tsx` | guest only | `RegisterPage` |
| `/forgot-password` | `app/(auth)/forgot-password/page.tsx` | guest only | `ForgotPasswordPage` |
| `/reset-password` | `app/(auth)/reset-password/page.tsx` | guest only | `ResetPasswordPage`; reads `uid`, `token`; `referrer: no-referrer` |
| `/robots.txt`, `/sitemap.xml`, `/opengraph-image`, icons | metadata routes | public | SEO, empty sitemap |

`app/(auth)/layout.tsx` wraps auth pages in `AuthShell`. `app/layout.tsx` renders the skip link,
`Providers`, `TopBar` (server component; shows `AccountNav` only if the session cookie exists)
and a scrolling `<main>`. There is no custom `error.tsx`, `not-found.tsx` or `loading.tsx`.

## 3. Directory structure

```
app/                     routes, root layout, providers, metadata routes
components/assets/svgs/  icon components
components/shell/        top-bar, account-nav, page-container
components/ui/atoms/     avatar, button, checkbox, field-*, form, skeleton, text-field, text-link, wordmark
components/ui/molecules/ checkbox-field, detail-row, form-actions, form-error, form-field, modal/*, notice,
                         page-header, panel, password-input, retry-notice, slow-request-notice
contexts/modal-context   modal stack
features/auth/           api/, hooks/, lib/, types/, ui/{atoms,molecules,organisms,templates}
features/profile/        lib/paths, ui/organisms, ui/templates
features/home/           ui/templates/home-page
hooks/                   useApiForm, useFieldBinder, useDelayedFlag, useTimedFlag
lib/                     api, endpoint, form-errors, cookies, seo, site-config, timeouts, cn
types/api.ts             generated from OpenAPI — do not edit
proxy.ts                 route guard
```

## 4. Data layer

- `lib/api.ts`: `httpClient = axios.create({ baseURL: "/api", timeout: 120 000, xsrfCookieName: "csrftoken", xsrfHeaderName: "X-CSRFToken" })`.
  A response interceptor wraps every failure in `ApiError(status, details)` and calls the
  registered unauthenticated handler unless the request set `skipSessionRedirect`.
- `api.get/post(url, zodSchema, …)` parses every response with Zod; a contract mismatch throws.
- `isUnauthenticated()` = status 401, or 403 with exactly DRF's "Authentication credentials were not provided."
- `features/auth/api/endpoints.ts` builds paths with `endpoint("/api/accounts/…/")` (type-checked
  against `types/api.ts`, then stripped to `/accounts/…`; the rewrite re-adds the slash).
- `features/auth/hooks/queries.ts`: `authKeys.user()`; `useCurrentUserQuery` (`me/`, staleTime 5 min);
  `useLoginMutation` seeds the user cache; other mutations are thin.
- `app/providers.tsx`: one `QueryClient` per browser; queries staleTime 30 s and one retry except for
  4xx; mutations never retry.

## 5. Auth on the client

| Concern | Implementation |
|---|---|
| Route protection | `proxy.ts` (cookie presence only) + `TopBar` cookie check |
| Login | `useLoginForm` → mutation → `router.replace(safeNextPath(next))` + `router.refresh()` |
| Register | `useRegisterForm` → `/login?reason=registered` (registration does not log in) |
| Logout | `useLogout` → API logout → always `useEndSession` (server action `clearSessionCookies` deletes `sessionid` + `csrftoken`, clears the query cache, goes to `/login`) |
| Expired session | `SessionExpiryWatcher` → `useSessionExpiry` registers the global handler → `/login?reason=expired&next=<current>` |
| Reset | `/forgot-password` shows the same confirmation whatever the outcome; `/reset-password` posts uid+token+password then `/login?reason=password-reset` |

## 6. Forms and validation

`useApiForm({ schema, defaultValues, submit, onSuccess, apiFields })`: RHF with `zodResolver`,
`mode: "onTouched"`; on failure `applyApiErrorsToForm` maps DRF `{field: [msg]}` to inputs via
`apiFields` (snake_case → camelCase), `non_field_errors`/`detail`/unmapped → one form error;
unreadable errors → "Something went wrong. Check your connection and try again."
`useFieldBinder` adds ids, `aria-invalid`, `aria-describedby` for hints and errors.
Client rules in `features/auth/lib/validation.ts` mirror Django's (min 8, not only digits, max
128; name ≤ 120) and are feedback only.

## 7. UI system

Design tokens ported from the phase-1 prototype ("UK road signage" palette) with light and dark
schemes via `prefers-color-scheme`. Atoms/molecules are small and accessible (native `<dialog>`
modal with focus return, `role="status"/"alert"` notices, skeletons hidden from screen readers,
loading buttons keep their width). `SlowRequestNotice` appears after 5 s ("The server may be
starting up") for Render cold starts. Modals are opened through `ModalContext.addModal({type, props})`
and rendered by `ModalManager` from a typed registry (`enums.ts`, `types.ts`).

## 8. Rendering

Pages are server components that pass `searchParams` into client organisms. All app routes are
dynamic (`ƒ`) because the root layout reads cookies in `TopBar`. Static: icons, OG image, robots,
sitemap. SEO via `lib/seo.ts` (`createPageMetadata`), everything `noindex` unless
`NEXT_PUBLIC_SITE_ENV=production`; production build fails without `NEXT_PUBLIC_SITE_URL`.

## 9. Environment

| Variable | Use |
|---|---|
| `NEXT_PUBLIC_SITE_ENV` | `development`/`preview`/`staging`/`production`; only production is indexable |
| `NEXT_PUBLIC_SITE_URL` | canonical base URL |
| `API_ORIGIN` | Django origin used by the rewrite (server only), default the Render URL |

## 10. Tooling, tests, build

ESLint 9 flat config: `next/core-web-vitals`, `next/typescript`, `typescript-eslint`
`strictTypeChecked`, Prettier compat. Prettier 88 cols. `npm run api:types` runs
openapi-typescript 7.13.0 against the **live** Render schema. `npm run icons` regenerates favicons.
**No tests** (Vitest was removed in `a3816b1`) and **no CI workflow**. No Dockerfile; deployment
target not documented in the repo.
