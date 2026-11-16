# Lash Pro Summit 2026

A responsive event site and member portal for a virtual global masterclass bringing artistry, ocular health, chemistry, and business strategy together.

## Run locally

```sh
npm run dev
```

The Replit preview runs on port 5000. For a production build, run `npm run build` and then `npm start`.

## Pages

- `/` — public Phase 1 summit page
- `/sign-in` and `/sign-up` — managed Clerk account access
- `/dashboard` — protected member overview
- `/agenda` — event schedule
- `/registration` — protected event RSVP

Sign-in uses the Replit-managed Clerk app. Development and production have separate user stores. RSVP records are stored in the Replit PostgreSQL database and associated with the authenticated Clerk user; the app does not collect names or email addresses again.

## Content notes

The public home page uses the approved title, tagline, date, start time, and format. Its Speakers and Agenda sections are labeled as coming later, and it does not show a countdown or event RSVP link. Existing sign-in, dashboard, agenda, and saved RSVP routes remain available.

The separate agenda page still uses “To be announced” entries until session details are confirmed. Speaker photos and social links remain absent until approved assets and official URLs are supplied.

## Checks

Phase 1 verification completed:

- `npm run check` — passed
- `npm run build` — passed
- Chromium layout checks at 320px, 768px, 1024px, and 1440px — no horizontal overflow
- Mobile navigation opened, closed with Escape, and returned focus to its toggle
- Speakers, Agenda, and About anchor targets resolved correctly

The signed-in flows were not retested in this phase; their routes and backend were not changed.
