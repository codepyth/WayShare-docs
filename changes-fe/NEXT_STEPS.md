# WayShare — build order

2026-10-21 · Mateen Nawaz

We build in the order the spec lists (`REQUIREMENTS.md`: phase 0, then phase 1). One step at a
time: a step is finished on the backend, integrated on the frontend and checked together
before the next one starts. No skipping ahead.

## The order

| Step  | What                                                       | Spec    | Status                        |
| ----- | ---------------------------------------------------------- | ------- | ----------------------------- |
| **A** | **Auth: register, login, logout, password reset**          | Phase 0 | **In progress — reset left**  |
| B     | Database foundation + design system                        | Phase 0 | Waiting for A                 |
| C     | Seed data, CI, error tracking, environments                | Phase 0 | Waiting for B                 |
| D     | Profile, with the 18+ confirmation                         | Phase 1 | Waiting for C                 |
| E     | Add vehicle                                                | Phase 1 | Waiting for D                 |
| F     | Post a trip, with the cost-share cap                       | Phase 1 | Waiting for E                 |
| G     | Browse trips, trip details, request a seat                 | Phase 1 | Waiting for F                 |
| H     | Driver accepts or declines; contact details on acceptance  | Phase 1 | Waiting for G                 |
| I     | Cancel, by either side, with a reason                      | Phase 1 | Waiting for H                 |
| J     | Both sides confirm completion and the cash amount          | Phase 1 | Waiting for I                 |
| K     | Transactional emails and the request-expiry job            | Phase 1 | Waiting for J                 |

Each later step gets its own detailed plan only when the step before it is done.

## Rules for every step

- The backend documents every endpoint with `@extend_schema`, deploys, and tells the
  frontend what changed. The frontend generates its types from `openapi.json`.
- Money in integer pence; times as `timestamptz` (ISO 8601 with offset, shown in
  `Europe/London`); UUID keys but human references (`WS-1042`) in URLs and responses.
- Soft delete via `deleted_at`; an `AuditLog` row on every status change.
- Python decides every business rule; the frontend only displays it.
- Errors in the standard DRF shape (field errors, `non_field_errors`, `detail`).

---

## Step A — Finish auth: password reset

The spec's phase 0 asks for "real auth: hashed passwords, session cookies, password reset".
Everything else in auth is done on both sides: register, login, logout, `me/`, change
password, session settings and schema annotations.

The email provider is not chosen yet (spec Q5), but that does not block this step: build it
with Django's console email backend, which prints the email to the server log. Only going live
needs the real provider.

### Backend

- [ ] `POST /api/accounts/password-reset/` with `{ "email": "…" }`.
      **Always returns `200`**, whether or not the email exists, so it cannot reveal who has
      an account. Sends the email only when the account exists and is active.
- [ ] `POST /api/accounts/password-reset/confirm/` with
      `{ "uid": "…", "token": "…", "new_password": "…" }`.
      Returns `200`, or `400` with field errors (bad or expired token, weak password).
- [ ] Use Django's built-in `PasswordResetTokenGenerator`: tokens become invalid once the
      password changes, so each link works once.
- [ ] `PASSWORD_RESET_TIMEOUT = 3600` (1 hour) — Django's default is 3 days.
- [ ] The email link points to the **frontend**, not Django:
      `{FRONTEND_URL}/reset-password?uid=…&token=…`. Add `FRONTEND_URL` as a setting.
- [ ] Throttle both endpoints (DRF `ScopedRateThrottle`, e.g. 5 an hour per IP). Rate limiting
      is otherwise phase 2 (spec Q24), but reset is the endpoint most open to abuse.
- [ ] Run new passwords through Django's password validators, as register and change
      password do.
- [ ] `@extend_schema` on both views (request, `200` response, errors).
- [ ] Still open from `BACKEND_AUTH_NOTES.md`: confirm `CSRF_TRUSTED_ORIGINS` includes the
      frontend origins, and add `@extend_schema(responses={200: MessageSerializer})` to
      logout.

After a reset, Django ends the user's other sessions automatically (the session stores a hash
of the password). That is what we want if someone else had access.

### Frontend

- [ ] "Forgot password?" link under the password field on the login page.
- [ ] `/forgot-password`: email field, then always the same message — "If an account exists
      for that email, we've sent a link. It expires in 1 hour."
- [ ] `/reset-password?uid=…&token=…`: new-password field (same rules and hint as register).
      An expired or used link says so, with a link to request a new one.
- [ ] On success, go to login with "Password reset. Log in with your new password."
- [ ] Both pages added to the guest-only pages in the route guard (`proxy.ts`).

### Done when

- [ ] Requesting a reset for an unknown email looks exactly the same as for a known one.
- [ ] A reset link (from the console email locally) sets a new password, and works only once.
- [ ] An expired or reused link shows a clear message and a way to get a new one.
- [ ] Logging in with the new password works; the old one does not.

## Decisions needed for step A

- Email provider (Q5) — needed before going live, not before building. For UK/EEA data,
  Amazon SES in London (`eu-west-2`) or Postmark are good fits.
- The production frontend URL, for `FRONTEND_URL` and `CSRF_TRUSTED_ORIGINS`.

---

## Step B — Database foundation + design system

Phase 0 requires the complete schema on Postgres before any feature is built (spec D15, D37).
The backend builds the database; the frontend builds the design system the feature screens
will use. There are no new endpoints in this step.

### Backend

**1. Postgres, in the right region**

- [ ] Check the Render service region. App and database must be in the UK or EEA (spec Q1);
      if it is a US region, move it now, before any data exists.
- [ ] Render Postgres in the same region; set `DATABASE_URL`.
- [ ] Local Postgres via `docker compose` (spec phase 0), so local and production match.

**2. Shared building blocks**

- [ ] Abstract base model: UUID `id`, `created_at`, `updated_at`, `deleted_at`.
- [ ] The three status enums, defined once (spec §6.4): `TripStatus`, `BookingStatus`,
      `ParcelStatus`.
- [ ] Reference generator for `WS-nnnn` (trips) and `BK-nnnn` (bookings). Decide random or
      sequential first: spec D19 says sequential ids leak volume.
- [ ] `AuditLog` (`actor`, `action`, `entity`, `entity_id`, `before`, `after`, `at`, `ip`)
      and one `record_transition(...)` helper that every status change calls. Call it from
      services, not signals (signals miss `queryset.update()`).

**3. The complete schema** (spec §6.3 — all tables now, later-phase columns nullable)

- [ ] `User`: add the missing `created_at`, `updated_at`, `stripe_account_id`; E.164
      validation on `phone`.
- [ ] `City`, `PickupPoint`, `RouteDistance` (city pair → miles) — not in the spec's list,
      but trips and the cap need them.
- [ ] `Vehicle`, `Trip`, `Booking`, `Review`, `Report`, `Declaration`, `Payment`,
      `ParcelDetail`, `HandoffPhoto`, `Dispute`, `Message`.
- [ ] `Trip` also gets `mileage_rate_pence` and `cap_formula_version` (spec D22 requires
      them; §6.3 forgets them). Never a `seats_left` column.
- [ ] `Booking` also gets the passenger's optional request message; seats accepted add
      `booking.seats`, not 1 (spec §9.3 has this wrong).
- [ ] `Block` (phase 2 needs "block a user") and an email log against the booking (spec
      §2.3) — both missing from the spec's list.
- [ ] Constraints: `seats_taken <= seats_total`, `fare_pence >= 0`, unique references,
      unique (`booking`, `author`) on `Review`, unique verified phone.
- [ ] Register every model in the Django admin.

### Frontend

- [ ] Port the rest of the prototype's design system into `components/ui` (tokens, panel,
      notice, skeleton, avatar and modal are done): badge, route display, data table, empty
      state, plate, select field, textarea, money input, sub-navigation, steps list.
- [ ] Top-bar navigation slots for the phase 1 sections, ready to fill from step D.

### Done when

- [ ] The backend runs on Postgres in the UK or EEA, locally and on Render, with every
      table migrated.
- [ ] Register, login, logout and password reset still work end to end against it.
- [ ] The design-system components are built and reviewed.

Then we write the plan for step C.

## Decisions needed for step B

- Render region — UK/EEA or not.
- `WS-` / `BK-` references: random or sequential.

---

## Noted for step D (profile)

The profile page already shows the user and changes the password. Step D adds editing the
name and mobile number — e.g. `PATCH /api/accounts/me/`. The phone number matters: in phase 1
drivers and passengers reach each other by phone once a booking is accepted, and registration
does not collect it.
