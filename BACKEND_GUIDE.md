# Backend Guide (wayshare-be)

> Written 2026-12-20 from the code; `PROJECT_CONTEXT.md` wins on anything specified there. Read from `main@c4cf9f8`. Verified locally with Python 3.14.6: `manage.py check`
> clean, `makemigrations --check` clean, `openapi.json` identical to a fresh generation, all
> migrations apply on SQLite, `manage.py test` runs **0 tests**.

## 1. Layout

```
wayshare_backend/   settings.py, urls.py, wsgi.py, asgi.py
apps/core/          BaseModel, soft delete, UniqueReferenceMixin, reference generator (no tables)
apps/accounts/      User, UserManager, serializers, views, urls, throttles, admin
apps/rides/         City, PickupPoint, RouteDistance, Vehicle, Trip, Booking, constants (no views)
openapi.json        generated contract (committed)
Dockerfile, compose.yaml, .github/workflows/ci.yml, .env.example
```

## 2. Entry points

- `manage.py` / `wsgi.py` / `asgi.py` → `DJANGO_SETTINGS_MODULE=wayshare_backend.settings`.
- `Dockerfile`: `python:3.14-slim`, `pip install -r requirements.txt`, `CMD runserver 0.0.0.0:8000`.
- `compose.yaml`: runs `migrate --noinput && runserver`, bind-mounts the code, named volumes
  `db-data` (SQLite) and `media`. Its env values are labelled local-only.

## 3. Settings (`wayshare_backend/settings.py`)

| Setting | Value / source |
|---|---|
| `SECRET_KEY` | `DJANGO_SECRET_KEY`, required (no default) |
| `DEBUG` | `DJANGO_DEBUG`, default `False` |
| `ALLOWED_HOSTS` | `DJANGO_ALLOWED_HOSTS` (list) |
| `DATABASES` | `DATABASE_URL`, default SQLite at `BASE_DIR/db.sqlite3` |
| `PASSWORD_HASHERS` | Argon2, then PBKDF2 (verify-only for old hashes) |
| `AUTH_PASSWORD_VALIDATORS` | Django's four defaults (similarity, min length 8, common, numeric) |
| `REST_FRAMEWORK` | `SessionAuthentication`; `IsAuthenticated`; spectacular schema; throttle rates `password_reset 5/hour`, `password_reset_confirm 10/hour` |
| `API_DOCS_ENABLED` | env, default = `DEBUG`; mounts `/api/schema/` and `/api/docs/` |
| Locale | `en-gb`, `Europe/London`, `USE_TZ=True` |
| Media | `MEDIA_ROOT=BASE_DIR/media`, not served by any URL |
| Email | Gmail SMTP if `EMAIL_USER` set, else console backend; `EMAIL_TIMEOUT=10` |
| CSRF/CORS | `CSRF_TRUSTED_ORIGINS`, `CORS_ALLOWED_ORIGINS` from env; `CORS_ALLOW_CREDENTIALS=True` |
| Sessions | `SESSION_COOKIE_AGE` 14 days, `SESSION_SAVE_EVERY_REQUEST=True` |
| Reset | `PASSWORD_RESET_TIMEOUT=3600`, `FRONTEND_URL` (default `http://localhost:3000`) |

**Not configured:** `LOGGING`, `CACHES` (throttles use the per-process LocMem default),
`STATIC_ROOT`, any `SECURE_*` / secure-cookie settings (removed in commit `e6b344d`).

Middleware order: Security → Session → CORS → Common → CSRF → Auth → Messages → XFrame.

## 4. Shared core (`apps/core`)

- `BaseModel` (abstract): `id` UUID4 PK, `created_at`, `updated_at`, `deleted_at`;
  `objects = SoftDeleteManager()` (live rows), `all_objects` (everything); `soft_delete()`,
  `restore()`, `is_deleted`. `.delete()` stays a hard delete by design.
- `SoftDeleteQuerySet`: `alive()`, `deleted()`, bulk `soft_delete()`, `restore()`.
- `UniqueReferenceMixin.save()`: on insert, wraps the save in a savepoint and, on
  `IntegrityError` caused by a reference clash, draws a new reference (up to 5 attempts).
- `generate_reference(prefix)`: `secrets.choice` over `23456789ABCDEFGHJKLMNPQRSTUVWXYZ`, 8 chars.

## 5. Accounts (`apps/accounts`)

**Model** `User(BaseModel, AbstractBaseUser, PermissionsMixin)`, table `users`. See
PROJECT_CONTEXT §6.2 for fields. `USERNAME_FIELD="email"`, `REQUIRED_FIELDS=["name"]`.
`avatar_upload_to` gives random file names under `avatars/`.

**Manager** `UserManager(BaseUserManager.from_queryset(SoftDeleteQuerySet))`: hides soft-deleted
users (so they cannot log in and their sessions resolve to anonymous); `create_user` lowercases
the whole email; `create_superuser` also sets `is_adult_confirmed=True`.

**Serializers** (`serializers.py`)

| Serializer | Rules |
|---|---|
| `RegisterSerializer` | fields `id, name, email, password(write), is_adult_confirmed(write, required)`; email lowercased and checked against `all_objects`; Django password validators; 18+ must be `True`; `create_user(...)` with keywords |
| `UserLoginSerializer` | `authenticate(email=lower, password)`; rejects `None`, suspended, deleted with "Invalid email or password." |
| `UserSerializer` | allowlist: `id, name, email, phone, driver_enabled, phone_verified_at, licence_checked_at, id_verified_at, last_login` |
| `ChangePasswordSerializer` | old password must match; new passes validators with `user=`; must differ |
| `PasswordResetSerializer.save()` | finds active, not suspended, not deleted user; builds `{FRONTEND_URL}/reset-password?uid=…&token=…`; `send_mail`; any exception logged with user id and swallowed |
| `PasswordResetConfirmSerializer` | decodes uid, checks user state and token, validators; `save()` sets password |

**Views** (`views.py`): `RegisterAPI` (201), `LoginAPI` (`login()` + returns `{user, csrf_token}`),
`LogoutAPI`, `MeAPI`, `ChangePasswordView`, `PasswordResetView`, `PasswordResetConfirmView`. All
public ones set `permission_classes=(AllowAny,)` explicitly.

**Throttles** (`throttles.py`): `BodyFieldRateThrottle` keys on a request-body field because
every request arrives from the Next.js server's IP. `PasswordResetThrottle` (email),
`PasswordResetConfirmThrottle` (uid). Only the two reset views use throttling.

**Admin**: `User` registered with a bare `ModelAdmin` (see PROJECT_CONTEXT §17.4 M4).

## 6. Rides (`apps/rides`)

Models only (PROJECT_CONTEXT §6.1, §6.3). `constants.py` defines `TripStatus`, `BookingStatus`,
`ParcelStatus`, `BookingKind`, `BootSize`, `Chattiness`, and `MILEAGE_RATE_PENCE=55`,
`CAP_FORMULA_VERSION="2026-1"`, `MAX_SEATS=8`. `Trip.clean()` checks pickup points belong to
their cities and the vehicle belongs to the driver; `Booking.clean()` forbids booking your own
trip. `clean()` is not called by `save()`, so these rules apply only where a serializer or form
calls `full_clean()`. `views.py` and `admin.py` are stubs; no URLs are included.

## 7. Error handling

DRF default exception handler: validation → `400 {field: [msgs]}` or `{non_field_errors: [...]}`;
unauthenticated → `403 {"detail": "Authentication credentials were not provided."}`; CSRF →
`403 {"detail": "CSRF Failed: …"}`; throttled → `429 {"detail": "Request was throttled. Expected available in N seconds."}`.
No custom handler, no error envelope, no logging config (only `logger.exception` in the reset serializer).

## 8. Background jobs, files, integrations

- Jobs: none. `REDIS_URL` reserved in `.env.example`.
- Files: `User.avatar` field only; no upload endpoint, no media URL route.
- Email: Gmail SMTP or console. Docs note Render's free tier blocks SMTP.
- Reserved env names for later phases: routing API, SMS, DVLA/DVSA, Stripe, storage, error tracking.

## 9. Tests and CI

No test files exist. CI (`.github/workflows/ci.yml`, on push to `main`/`wdev` and PRs to `main`):
install, `check`, `makemigrations --check --dry-run`, regenerate `openapi.json` and `diff`.

## 10. Deployment

Current repo: Docker + `runserver` only. Commit `e6b344d` (2026-11-09, "fully dockerized project")
removed `build.sh` (Render build), `gunicorn`, `whitenoise`, `psycopg`, `RENDER_EXTERNAL_HOSTNAME`,
`STATIC_ROOT`/WhiteNoise storage, the "DATABASE_URL required when DEBUG is off" rule and the
production block (`SECURE_PROXY_SSL_HEADER`, `SECURE_SSL_REDIRECT`, `SESSION_COOKIE_SECURE`,
`CSRF_COOKIE_SECURE`). The spec still describes Render + Neon as live. The deployed state could
not be checked from this environment.
