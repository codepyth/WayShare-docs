# REQUIREMENTS.md

Phase checklists in copy-into-an-issue form, plus the UK legal register.

> A focused view of `PROJECT_CONTEXT.md` §2 and §9 — part of the WayShare v1 specification.
> **If the two disagree, `PROJECT_CONTEXT.md` wins.**

**The "deliberately out" list matters more than the "in" list.** It is what stops six things
shipping at forty per cent.

---

## Phase 0 — Foundations · *no users*

```
[ ] Limited company registered (£100 online, Companies House) + business bank account
[ ] ICO data protection fee paid
[ ] Hosting + Postgres in a UK or EEA region — deferred: Render + Neon retired 2026-12-20, Docker only for now
[~] Repo ✓, CI ✓ — staging/prod split and error tracking still to do
[ ] COMPLETE database schema for the whole product — later-phase columns nullable
[x] Real auth: hashed passwords, session cookies, password reset (reset built 2026-10-21; real email provider pending, Q5)
[ ] Design system in code: token block + the 12 components
[x] OpenAPI schema generated from the Python models and committed (CI checks it)
[ ] TypeScript types generated from it for the frontend
[x] Auth seam between the two services decided — Next.js proxy (2026-10-16)
[ ] docker compose bringing up Postgres + API + web together
[ ] AuditLog writing on every state transition
[ ] Seed script producing identical demo data for backend and frontend
```

**Out:** every user-facing feature · anything to do with money · admin tooling beyond database
access · tests beyond the auth flow.

**Done when:** an empty app is deployed at the real domain on UK/EEA infrastructure, a user can
register and log in, and the frontend can build against the committed contract.

---

## Phase 1 — The loop works · *invite only · cash, recorded*

```
[ ] Register / log in / profile, with an 18-or-over confirmation
[ ] Add vehicle, once: make, model, colour, registration, boot size
[ ] Post a trip: route, pickup + drop-off points, date, time, seats, fare per seat
[ ] Cost-share cap enforced on the fare field — client AND server
[ ] Browse trips, trip details, request a seat
[ ] Driver reviews the request and accepts or declines
[ ] Contact details revealed only on acceptance (phone numbers)
[ ] Cancel, by passenger and by driver, with a reason
[ ] Both sides confirm completion AND confirm the cash amount handed over
[ ] Transactional email: request, acceptance, decline, cancellation, day-before reminder
[ ] Background job moving requested → expired after a timeout
```

**Out:** payments of any kind · reviews and ratings · ID verification · phone verification ·
parcels · in-app messaging (phone numbers do the job) · push notifications · filters and
sorting beyond route + date · admin console (use the database).

**The cash record.** Both parties confirm what was handed over. That gives an agreed record, a
dispute trail, and the data to price phase 3. **It does not give anyone financial protection,
and the wording must never suggest it does** — it is *evidence*, not a guarantee, and UK
consumer law prohibits overstating protection.

**Done when:** five real journeys posted, booked, travelled and confirmed by both sides, with
no manual intervention, and nobody had to ask how anything worked.

**GATE — do not open this to strangers.** No verification, no reporting route, no terms.

---

## Phase 2 — Trust, compliance, public launch · *cash, recorded*

```
[ ] Phone verification by SMS code — one account per number
[ ] Driving licence check: driver enters a DVLA share code, you verify entitlement
[ ] Vehicle checks from the registration: MOT status/history (DVSA MOT History API),
    tax and vehicle details (DVLA developer APIs)
[ ] Driver declarations, timestamped, text version stored:
    insurer confirmed for cost-shared car sharing, valid MOT, taxed, licence held
[ ] Two-way reviews after every completed trip — public, permanent
[ ] Report a user, block a user, admin suspend within minutes
[ ] Terms of service, privacy notice, cookie policy, prohibited conduct policy
[ ] Online Safety Act: illegal-content risk assessment + complaints route
[ ] Accessibility pass to WCAG 2.2 AA
[ ] Account deletion and data export
[ ] Minimal admin console: users, trips, bookings, reports, suspend
[ ] Rate limiting on login, registration, password reset and SMS verification
```

**Out:** payments (still cash) · ID document and selfie verification (phone + licence + vehicle
is proportionate; biometrics bring special-category obligations you do not want yet) · parcels
· more corridors · messaging.

**On fake reviews:** you cannot seed them, write them yourself, or incentivise positive ones.
Specifically prohibited under UK consumer law, enforcement is active. An empty reviews section
is fine; a fabricated one is a legal problem.

**Done when:** a stranger can register, verify their phone, be checked as a driver, post or
book, travel, review the other person and report a problem — and you can suspend an account and
respond to a report the same day.

**THIS IS THE PUBLIC LAUNCH GATE.** Everything before it is testing. Do not market until done.

---

## Phase 3 — Money on the platform · *revenue starts*

```
[ ] Stripe Connect — Stripe handles driver onboarding and identity checks
[ ] Charge at booking → hold → release on confirmation
[ ] Written cancellation policy, implemented as refunds
[ ] Commission on each completed transaction
[ ] Cost-share cap enforced server side
[ ] Reconcilable payment ledger + receipts for both sides
[ ] HMRC digital platform reporting readiness — collect seller details from the start
[ ] Total price up front, including commission
[ ] Copy says "payment is held securely" — never "escrow"
```

**Out:** parcels (next phase, and now genuinely possible) · wallets, stored balances, credits
(holding customer funds yourself is regulated — let Stripe hold everything) · subscriptions ·
promo codes and referral credit.

**Worker-status note.** Once you set prices and take commission, whether drivers are workers
becomes live — that is what *Uber v Aslam* turned on. **Drivers setting their own fare within
the cap, and free to accept or decline anyone, is a meaningful part of the answer.** Raise it
with your solicitor at this phase, not later.

**Done when:** money moved end to end for a real trip, a cancellation produced a correct refund,
one dispute was resolved manually, and the ledger balances against Stripe.

---

## Phase 4 — Parcels · *the differentiator*

```
[ ] Browse trips with boot space; post a parcel request
[ ] Prohibited items list + explicit sender declaration recorded PER PARCEL
[ ] Photo at collection and at delivery, timestamped and stored
[ ] Receiver PIN confirmation — the only thing that releases payment
[ ] Status timeline: requested → accepted → collected → in transit → delivered → confirmed
[ ] Human-run dispute process against the photo evidence, with a filing window
[ ] Per-parcel value cap stated in the terms
[ ] Goods-in-transit / business-use insurance guidance + recorded declaration
[ ] Vehicle eligibility: exclude vehicles over 3,500 kg gross plated weight
[ ] Photos undeletable while a dispute window is open
```

**Out:** live GPS tracking ("status updates are honest; a moving map you cannot back up is
not") · automated fraud detection · insurance products of your own · cross-border parcels.

**The legal step change.** Parcels are commercial carriage. **There is no cost-sharing relief
for goods:** drivers earning from parcel delivery have taxable trading income, need appropriate
insurance, and you need clear liability terms. Budget real time with a solicitor and a broker
**before** this phase.

**Done when:** ten parcels delivered and confirmed by receivers, and one dispute resolved from
photo evidence alone without either party escalating.

---

## Phase 5 — Hybrid and depth

```
[ ] One trip carrying a passenger AND a parcel, priced separately
[ ] In-app messaging, replacing phone-number reveal
[ ] ID document + selfie verification, with a verified badge
[ ] Push and email notification preferences
[ ] Birmingham, Leeds and Glasgow corridors
[ ] Saved routes and recurring trips
```

**Watch out.** Messaging **raises Online Safety Act duties** — moderation, reporting on
messages, stronger children's-risk controls (being 18+ only helps considerably). Selfie
matching is **biometric, special category under UK GDPR** — explicit consent, a DPIA, short
retention. That is why it sits here and not in phase 2.

**Done when:** a driver has completed one journey carrying both, and been paid correctly for
both.

---

## Phase 6 — Scale

React Native apps · route matching and suggestions · driver payout scheduling and statements ·
referral programme · business or bulk sending. **No fixed order — let real usage choose.**

---

## The cost-share cap

```
max_fare_per_seat_pence = floor( (distance_miles × 55) / (seats_total + 1) )
```

55p = HMRC approved mileage rate, first 10,000 miles in a tax year (25p thereafter), the
accepted proxy for full running cost. Dividing by `seats_total + 1` treats the driver as one of
the occupants, keeping total receipts strictly below running cost even at full capacity.

| Route | Miles | Seats | Running cost | Cap per seat |
|---|---:|---:|---:|---:|
| London → Manchester | 199 | 4 | £109.45 | £21.89 |
| London → Birmingham | 126 | 3 | £69.30 | £17.33 |
| Birmingham → Manchester | 88 | 2 | £48.40 | £16.13 |
| London → Glasgow | 412 | 4 | £226.60 | £45.32 |

1. Show the suggested fare and the maximum live as the driver types: *"Kept within a fair share
   of running costs, so your trip stays within UK cost-sharing rules."*
2. Reject above-cap values **in the form and on the server**.
3. Store the rate and formula version per trip.
4. Never "fare", "price", "earnings" or "profit" on the driver side — **"cost share"** and
   **"contribution"**.

---

## UK legal and compliance, by phase

| Area | Item | By |
|---|---|---|
| Operating model | **Advice:** solicitor confirms the cost-sharing structure in writing | 2 |
| Operating model | Cap fares to running costs *in the product* | 1 |
| Operating model | Goods vehicle operator licensing — record weight, exclude >3,500 kg | 4 |
| Insurance | Driver declaration: personal motor policies commonly exclude carriage for hire or reward. Many UK insurers accept cost-shared car sharing, but the driver must confirm it. Explicit, timestamped, policy text version stored — not a buried checkbox | 2 |
| Insurance | **Advice:** platform public liability + professional indemnity, and cyber cover | 2 |
| Insurance | **Advice:** goods in transit — a motor policy covers the vehicle, not someone else's cargo | 4 |
| Data protection | Pay the ICO data protection fee | 0 |
| Data protection | Host in the UK or EEA | 0 |
| Data protection | Privacy notice, lawful bases, retention schedule — contract for the account and bookings, legitimate interests for safety and fraud, consent for marketing only | 2 |
| Data protection | Account deletion and data export, reconciled with dispute retention | 2 |
| Data protection | DPIA for ID verification (selfie matching is biometric) | 5 |
| Data protection | Cookies — strictly necessary only needs no consent banner, just an explanation. Keep it that way as long as you can | 2 |
| Consumer law | Terms of service and pre-contract information (distance-selling rules) | 2 |
| Consumer law | No fake reviews, and no overstated protection | 2 |
| Consumer law | Total price up front | 3 |
| Online safety | Illegal-content risk assessment + complaints route with a human behind it | 2 |
| Online safety | **18 and over only**, enforced at registration and stated in the terms | 1 |
| Accessibility | WCAG 2.2 AA from the first component (Equality Act 2010) | 0 |
| Company/tax | Register a limited company — not a sole trader | 0 |
| Company/tax | VAT threshold £90,000 rolling twelve months | 3 |
| Company/tax | HMRC digital platform reporting — likely applies once you take commission | 3 |
| Company/tax | Tell drivers where they stand: cost-shared contributions within running costs are generally not taxable; parcel income is trading income and is | 2 / 4 |

### Professional advice, by phase

- **Before phase 2 goes public** — a solicitor with marketplace or transport experience
  (cost-sharing model, fare cap, terms, driver declarations, liability when two users meet
  through your platform); an insurance broker (platform PL and PI, what to require of drivers).
- **Before phase 3 switches payments on** — an accountant (HMRC platform reporting, what to
  collect from drivers, how to describe their tax position); the solicitor again (cancellation
  and refund policy, worker status).
- **Before phase 4 carries its first parcel** — solicitor and broker together (who bears the
  loss, value cap, prohibited items, whether terms and insurance actually agree).

**None of this blocks phases 0 and 1** — they are invite-only with no money. **Book the
solicitor while phase 1 is being built**, so the advice arrives when phase 2 needs it rather
than becoming the thing that blocks launch.

> Not legal, tax or financial advice. Figures verified against gov.uk in September 2026: HMRC
> approved mileage rate 55p/mile first 10,000 miles · VAT threshold £90,000 · Companies House
> online incorporation £100 · goods vehicle operator licence threshold 3,500 kg.
> **Re-check before relying on them — two of these changed recently.**

---

## Requirements still undecided

Commission percentages · per-parcel value cap · prohibited items list · cancellation and refund
policy text · request-expiry timeout · data retention durations · rate-limiting policy.
See `PROJECT_CONTEXT.md` §20.
