# API Reference

> Written 2026-12-20 from the code; `PROJECT_CONTEXT.md` wins on anything specified there. Source: `apps/accounts/{urls,views,serializers}.py` and `openapi.json` on
> `wayshare-be@c4cf9f8`; responses below were produced by a local run.
> Browser path = what the frontend calls (`/api/...` on its own origin, no trailing slash);
> Django path = after the Next.js rewrite.

Conventions: JSON bodies; session cookie auth; authenticated writes need `X-CSRFToken`.
Errors use DRF defaults: `400 {field: [..]}` / `{non_field_errors: [..]}`, `403 {detail}`, `429 {detail}`.
Unauthenticated is **403** `{"detail": "Authentication credentials were not provided."}`.

| Method | Django path | Auth | Throttle | Frontend caller |
|---|---|---|---|---|
| POST | `/api/accounts/register/` | public | — | `authApi.register` ← `useRegisterForm` ← `/register` |
| POST | `/api/accounts/login/` | public | — | `authApi.login` ← `useLoginForm` ← `/login` |
| POST | `/api/accounts/logout/` | session + CSRF | — | `authApi.logout` ← `useLogout` ← `LogoutButton` (top bar) |
| GET | `/api/accounts/me/` | session | — | `authApi.me` ← `useCurrentUserQuery` ← `AccountNav`, `ProfileSummary` |
| POST | `/api/accounts/change-password/` | session + CSRF | — | `authApi.changePassword` ← `ChangePasswordModal` ← `/profile` |
| POST | `/api/accounts/password-reset/` | public | 5/hour per email | `authApi.passwordReset` ← `/forgot-password` |
| POST | `/api/accounts/password-reset/confirm/` | public | 10/hour per uid | `authApi.passwordResetConfirm` ← `/reset-password` |
| GET | `/api/schema/`, `/api/docs/` | public | — | `npm run api:types` (schema only) |
| * | `/admin/` | staff session | — | — |

## POST /api/accounts/register/
Request `{ "name": str, "email": email, "password": str, "is_adult_confirmed": true }`
- `201 { "id": uuid, "name", "email" }` (email lowercased). Does **not** log in.
- `400` e.g. `{"email": ["user with this email already exists."]}`,
  `{"is_adult_confirmed": ["You must be 18 or over to use WayShare."]}` or `["This field is required."]`,
  `{"password": ["This password is too short…", "This password is too common."]}`.

## POST /api/accounts/login/
Request `{ "email", "password" }`
- `200 { "user": User, "csrf_token": str }`, sets `sessionid` (HttpOnly, Lax) and `csrftoken` (Lax). Session key rotated by `login()`.
- `400 {"non_field_errors": ["Invalid email or password."]}` (also for suspended/deleted accounts).

`User` = `{ id, name, email, phone, driver_enabled, phone_verified_at, licence_checked_at, id_verified_at, last_login }`.

## POST /api/accounts/logout/
No body. `200 {"message": "Logged out successfully"}`. `403` without CSRF token or session.
The frontend clears cookies locally whatever the result.

## GET /api/accounts/me/
`200 User`. `403` when logged out → frontend ends the session and shows "Your session has ended."

## POST /api/accounts/change-password/
Request `{ "old_password", "new_password" }`. `200 {"message": "Password changed successfully"}`.
`400 {"old_password": ["Current password is incorrect."]}`, validator messages on `new_password`,
or "New password must be different from the current one." The current session stays valid;
other sessions end.

## POST /api/accounts/password-reset/
Request `{ "email" }`. Always `200 {"message": "If an account exists for that email, we've sent a link. It expires in 1 hour."}`.
Sends `{FRONTEND_URL}/reset-password?uid=<b64 uuid>&token=<token>` only to active, not suspended,
not deleted users. `429` after 5 requests per email per hour (per process; LocMem cache).

## POST /api/accounts/password-reset/confirm/
Request `{ "uid", "token", "new_password" }`. `200 {"message": "Password reset. Log in with your new password."}`.
`400 {"token": ["This reset link is invalid or has expired."]}` or `{"new_password": [...]}`.
Link works once (token depends on the password hash); other sessions end.

## Frontend ↔ backend mismatches found

| # | Observation | Effect |
|---|---|---|
| 1 | Backend has `bio`, `avatar` on `User`; not in `UserSerializer` | Profile shows initials only; consistent today |
| 2 | Profile shows "Mobile number … Not added yet" but there is no endpoint to set `phone`, and register does not collect it | User cannot add the number the phase 1 contact rule depends on (planned as step D, `PATCH /me/`) |
| 3 | Duplicate-email message differs by case: model validator "user with this email already exists." vs custom "An account with this email already exists." | Inconsistent copy |
| 4 | Signed-in user opening a reset link is redirected to `/` by `proxy.ts` (reset is guest-only) | Link is lost; must log out first |
| 5 | `csrf_token` in the login response is unused (axios reads the cookie) | Harmless |
| 6 | Frontend detects expiry by matching DRF's English message on 403 | Works (no LocaleMiddleware); brittle if messages change |
| 7 | `api:types` reads the live Render schema, not `openapi.json` in the repo | Types follow the deployment; today they match `main` |

## Planned (not built)

Per `WayShare-docs/changes-fe/NEXT_STEPS.md`: `PATCH /api/accounts/me/` (step D), then vehicles,
trips (with server-side cap), browse/search, booking request/accept/decline, cancel, dual
completion, emails + expiry job (steps E–K).
