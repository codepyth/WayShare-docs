# Development Guide

> Written 2026-12-20 from the code; `PROJECT_CONTEXT.md` wins on anything specified there. Commands verified in a Linux container unless noted.

## 1. Prerequisites

- Backend: Docker Desktop, or Python 3.14.
- Frontend: Node 22 (verified with 22.23), npm.

## 2. Run the backend

```bash
cd wayshare-be
docker compose up --build          # API http://localhost:8000/api/, Swagger /api/docs/
docker compose exec api python manage.py createsuperuser
docker compose logs -f api         # password-reset emails print here
docker compose down -v             # wipe the SQLite volume
```

Without Docker:

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env               # set DJANGO_SECRET_KEY (no default by design)
python manage.py migrate && python manage.py runserver
```

`CSRF_TRUSTED_ORIGINS` must include the frontend origin (`http://localhost:3000`) or every
authenticated write through the proxy fails with "Origin checking failed".

## 3. Run the frontend

```bash
cd wayshare-fe
npm ci
cp .env.example .env.local
# point at a local backend instead of Render:
echo "API_ORIGIN=http://127.0.0.1:8000" >> .env.local
npm run dev                        # http://localhost:3000
```

On a fresh clone run `npx next typegen` (or `npm run build`) once before `npm run typecheck`,
otherwise `PageProps`/`LayoutProps` are undefined.

## 4. Checks before pushing

Backend (same as CI):
```bash
python manage.py check
python manage.py makemigrations --check --dry-run
python manage.py spectacular --format openapi-json --file openapi.json --validate
python manage.py test               # currently 0 tests
```

Frontend (no CI yet, run by hand):
```bash
npm run typecheck && npm run lint && npm run format:check && npm run build
```

## 5. Changing the API (contract workflow)

1. Change models/serializers/views; add `@extend_schema(responses=…)` whenever the response
   differs from the input serializer or the status is not 200.
2. `makemigrations` if models changed.
3. Regenerate `openapi.json`, review the diff, commit it with the change.
4. Once deployed, in the frontend run `npm run api:types` and add/adjust the Zod schema with
   `satisfies z.ZodType<Schemas["…"]>`; register the path in `features/<x>/api/endpoints.ts`.
5. Map any new request field names in the form's `apiFields` so server errors land on inputs.

## 6. Conventions

Backend
- Every model inherits `BaseModel`; use `soft_delete()`, never `.delete()` in app code.
- Uniqueness on re-creatable rows is conditional on `deleted_at IS NULL` (`ALIVE`).
- Money `*_pence` integers; timestamps aware UTC; references via `gen_*_reference` + `UniqueReferenceMixin`.
- Response serializers list fields explicitly (never `__all__`).
- Call managers with keyword arguments.
- Public endpoints declare `permission_classes = (AllowAny,)` explicitly.
- Throttle by a body field or account, not IP (all traffic comes from the Next.js server).
- Tables named in `Meta.db_table` to match the ERD.

Frontend
- One folder per feature: `api/`, `hooks/`, `lib/`, `types/`, `ui/{atoms,molecules,organisms,templates}`.
- Never hand-write API types; request types from `types/api.ts`, responses as Zod schemas.
- Forms: `useApiForm` + `useFieldBinder`; client rules only mirror the server.
- Page metadata through `createPageMetadata`; signed-in pages `noIndex: true`.
- New guest-only pages go in `GUEST_ONLY_PATHS` (`features/auth/lib/session.ts`).
- New modals: add to `ModalType`, `ModalPropsMap`, and the `MODALS` registry.
- WCAG 2.2 AA: labels, `aria-describedby`, visible focus, notices with roles.
- Copy rules from the spec: "Driver/Passenger/Sender", "cost share/contribution", "Parcel", £ with two decimals, 24-hour times, miles.

## 7. Branching (observed from git history)

- Backend: work on `wdev`, PR into `main`. CI runs on both.
- Frontend: `mateen_dev` → `dev` → `master` by PR.
- Spec rule (WayShare-docs §17.3): "Done = live" — after merging, check the deployed URL.

## 8. Where the documentation lives

Both code repositories are public and gitignore `/docs/`. Specification and internal notes live
in `WayShare-docs`. Do not commit secrets, `.env` files or internal documents to the code repos.
