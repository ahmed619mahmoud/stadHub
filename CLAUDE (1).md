# StadHub — Amateur Football Platform (Egypt)

> This file is auto-read by Claude Code at the start of every session in this repo.
> Keep it updated as decisions change — it is the single source of truth for context,
> so Claude Code doesn't need re-explaining every time.

## Naming note
The platform/company name is **StadHub**. "Hagz" (an Egyptian Arabic term for a casual
pickup football game) is kept as the name of the casual-game booking feature only —
not the platform brand. E.g. "Start a Hagz" is a button label inside StadHub, the same
way "Reels" is a feature inside Instagram. Do not use "Hagz" as the app/company name in
code, package names, repo names, or user-facing branding — use StadHub.

## Product Vision
A platform for Egypt's amateur football scene, starting in Cairo, Giza, and Alexandria.
Two sides of the marketplace:
- **Players** — join casual pickup games ("Hagz") and register for real tournaments
- **Organizers** — academies (e.g. Kick Academy, FootFit) create and run tournaments,
  collect entry fees safely, manage teams, and get paid out automatically

Core problem being solved: players don't trust leagues with their money, and payment
collection for amateur tournaments is currently manual and unreliable (WhatsApp groups,
cash, no escrow). StadHub fixes this with in-app escrow payments and a reliability-score
trust system.

## Three Portals
1. **Player app** — mobile-first responsive web app (NOT native yet — ship as a website
   first, wrap in Capacitor/React Native only after validation)
2. **Organizer dashboard** — desktop-first web app (admin/data-entry tool)
3. **Admin panel** — internal tool for the platform owner: organizer KYC approval,
   dispute resolution, platform-wide revenue, venue owner onboarding

## Tech Stack (decided)
- **Framework:** Next.js (App Router, TypeScript) — one codebase, route groups for
  `/app` (player), `/dashboard` (organizer), `/admin`
- **Styling:** Tailwind CSS, using the design tokens below (do not invent new colors)
- **Backend/DB:** Supabase (Postgres + Auth + Storage + Realtime) — fastest path for a
  frontend-led solo build; migrate off only if/when scale demands it
- **Auth:** Phone number + OTP (Egyptian users expect this over email/password)
- **Payments:** Paymob (cards, Vodafone Cash, Fawry) — Egypt-standard gateway
- **Hosting:** Vercel (frontend), Supabase Cloud (backend)
- **Video/streaming:** embed organizer's Facebook/YouTube Live link in v1 — do not
  build custom video infra
- **Maps:** Google Maps SDK for venue locations

## Design System (from approved Figma-bound prototype)
Palette: "Copper Aquamarine Dream"
```
--bg:        #FFFFFF
--surface-2: #F5F0E8
--surface-3: #EAE2D6
--turf:        #30525C   /* deep teal — structure, nav, headers */
--turf-bright: #4C848D   /* mid teal — progress fills, highlights */
--gold:        #C35627   /* burnt orange — primary CTAs (Join, Pay, Register) */
--gold-dim:    #D6794D   /* secondary highlight — featured banners, live badges */
--chalk:       #23302F   /* primary text */
--chalk-dim:   #8B8680   /* muted text */
--line:        #E3DCD2   /* borders */
--danger:      #EF4444
```
Fonts: **Anton** (display/headlines), **Plus Jakarta Sans** (body), **JetBrains Mono**
(scores, times, stats — anything numeric/data-like).

Motion: use spring-like easing (`cubic-bezier(.34,1.56,.64,1)` for taps/pops,
`cubic-bezier(.16,1,.3,1)` for page transitions). Buttons lift on hover, compress on
click. Sticky headers with soft shadow on scroll. Respect `prefers-reduced-motion`.

Reference file: `hagz_full_platform_prototype.html` (in this repo) is the approved
visual/UX spec — match it screen-for-screen unless told otherwise.

## Core Data Entities (starting schema — refine via migrations, don't hardcode)
- `users` (players): phone, name, city, preferred_format, skill_level, reliability_score
- `organizers`: name, city, kyc_status, bank_account, verified_badge
- `venues`: name, city, owner_type (organizer | independent), price_per_hour, contracted_hours
- `teams`: name, captain_id, tournament_id (nullable — teams can exist standalone too)
- `team_members`: team_id, user_id, role
- `tournaments`: organizer_id, name, format (5v5/7v7/11v11), city, venue_id, entry_fee,
  max_teams, status (draft/open/live/completed)
- `matches`: tournament_id (nullable for casual Hagz), team_a, team_b, score, status, venue_id, scheduled_at
- `hagz_games` (casual pickup games — separate lifecycle from tournaments): venue_id,
  scheduled_at, max_players, price_per_player
- `payments`: user_id, amount, type (tournament_entry | hagz_split | payout), status
  (pending/held_escrow/released/refunded/failed), provider_ref
- `ratings`: match_id, rater_id, rated_id (or rated_venue_id), stars
- `disputes`: reported_by, organizer_id, match_id, issue_type, status
- `notifications`: user_id, type, message, read

## Business Rules (do not violate these when generating logic)
1. **Escrow, not instant payout.** Player payments are held until the organizer
   confirms a match was played, then released. Never auto-release on payment alone.
2. **Tournaments and Hagz are separate objects.** A Hagz booking is not a tournament
   registration, even though they may share a venue. Keep their lifecycles independent.
3. **Reliability score** is affected by: no-show reports, ratings after matches,
   payment completion. It is visible on player profiles and organizer team lists.
4. **Verified Organizer badge** only appears after KYC approval (admin action) — never
   show it by default.
5. **Off-peak venue booking**: venues can have `contracted_hours` (owned by an
   organizer) and open hours (bookable by anyone). Never double-book a contracted slot.
6. **All money amounts are in EGP.** Platform fee is a % taken on top of entry fees
   (configurable per tournament, default ~5%).

## Build Phases (build in this order — do not skip ahead)
1. **Foundation** — Next.js + Tailwind scaffold matching design tokens, Supabase
   project + auth (phone OTP), base schema migrations
2. **Core loop** — organizer creates tournament → team registers & pays (Paymob
   sandbox) → fixtures auto-generate → organizer enters results → standings update
3. **Trust & money** — real escrow flow, payout automation, dispute flow, ratings,
   reliability score calculation
4. **Casual Hagz booking** — second core loop, venue listings, split payments, waitlist
5. **Stats, Feed, Live** — manual match-event logging, livestream embedding, feed tab
6. **Scale** — Directory, Alexandria expansion, native app wrapper, admin panel depth

## Working Conventions for Claude Code
- Work in small, reviewable increments — one feature/screen per commit
- Write in TypeScript, strict mode on
- Use Supabase migrations for every schema change (never edit the DB by hand)
- Write basic tests for payment logic and standings calculation specifically — these
  are the highest-cost-of-bug areas
- Ask before adding new npm dependencies not already in this file
- When in doubt about a UX detail, check `hagz_full_platform_prototype.html` before
  guessing
- Do not implement real video infrastructure, real computer-vision stats, or native
  mobile wrappers until Phase 5–6 — earlier phases explicitly exclude these
