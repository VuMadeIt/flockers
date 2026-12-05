# AGENTS.md

How we build Flockers (Squad Swap) with three people working at the same time. Every person, and every coding agent they run, reads this before touching the repo.

## The product in one paragraph

A squad is 3 friends (2 to 4 allowed). A squad picks a mode: **dating**, **friends** or **club**. We match it with one other squad in the same mode and the same city, using shared interests and a small number of mutual friends. Both squads say yes, then the app picks a venue, an activity and a time, and both squads confirm. After the meetup everyone rates it, and that feeds back into matching.

## Stack (default, change it on day 1 if we agree)

- Next.js (App Router) + TypeScript, deployed on Vercel
- Supabase: Postgres, auth (email magic link), storage for photos, realtime for the squad chat
- Google Places API for venues
- Vitest for unit tests, Playwright for one end-to-end happy path
- No LLM calls in matching. Matching is plain scoring code so it's cheap, fast and easy to explain.

## Who owns what

Each person owns one lane. You can read anything, but only change files in your own lane. If you need something changed in someone else's lane, ask them or open a PR and tag them.

| Lane | Owner | Owns | Folders |
|---|---|---|---|
| A. Squads | Person A | Sign up, profiles, interests, friends, creating a squad, inviting friends, the squad home screen | `app/(squads)/`, `src/squads/`, `supabase/migrations/` |
| B. Matching | Person B | The matching pool, scoring, picking who to show, the match card, accept/pass, rating after a meetup | `app/(match)/`, `src/matching/` |
| C. Meetups | Person C | Picking a venue, activity and time, confirming, the shared chat, reminders, safety (report, block, share location with a friend) | `app/(meetup)/`, `src/meetups/` |

Shared, changed only by a PR that all three approve:

- `src/types/` (the contracts below)
- `src/lib/` (db client, auth helpers, UI primitives)
- `app/layout.tsx`, global styles, `package.json`

Person A owns the database schema. B and C send their table changes to A as a migration in a PR, so we never have two migrations fighting.

## Repo layout

```
app/
  (squads)/        A: /signup, /profile, /squad/new, /squad/[id], /invite/[code]
  (match)/         B: /match, /match/[id], /rate/[meetupId]
  (meetup)/        C: /meetup/[id], /meetup/[id]/chat
  layout.tsx       shared
src/
  types/           shared contracts, see below
  lib/             shared db client, auth, ui
  squads/          A
  matching/        B
  meetups/         C
  mocks/           fake squads, matches and meetups so nobody waits on anybody
supabase/
  migrations/      A
tests/
  e2e/             one full flow, shared
```
