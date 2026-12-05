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

## Contracts (write these first, together)

These types and functions are how the three lanes talk to each other. We agree on them in the first hour and put them in `src/types/`. After that, each lane builds against the mocks in `src/mocks/` and we swap in the real thing when it's ready.

```ts
// src/types/index.ts
export type Mode = "dating" | "friends" | "club";

export interface Member {
  id: string;
  name: string;
  age: number;
  photoUrl: string;
  interests: string[];          // from a fixed list, see src/lib/interests.ts
  friendIds: string[];          // people they know on the app
}

export interface Squad {
  id: string;
  name: string;
  mode: Mode;
  city: string;
  members: Member[];            // 2 to 4, usually 3
  clubName?: string;            // only for mode "club"
  availability: TimeSlot[];     // when the whole squad is free
  status: "forming" | "ready" | "matched" | "paused";
}

export interface TimeSlot { start: string; end: string }   // ISO strings

export interface Match {
  id: string;
  squadA: string;
  squadB: string;
  score: number;                // 0 to 100
  reasons: string[];            // "You both like climbing", "2 mutual friends"
  votes: Record<string, "yes" | "no">;   // memberId -> vote
  status: "proposed" | "accepted" | "declined" | "expired";
}

export interface Meetup {
  id: string;
  matchId: string;
  venue: { name: string; address: string; placeId: string; lat: number; lng: number };
  activity: string;             // "Bouldering, then tacos next door"
  startsAt: string;
  confirmedBy: string[];        // memberIds
  status: "planning" | "confirmed" | "done" | "cancelled";
}
```

Functions each lane exposes to the others:

| From | Function | Used by |
|---|---|---|
| A | `getSquad(id): Promise<Squad>` | B, C |
| A | `getReadySquads(mode, city): Promise<Squad[]>` | B |
| B | `scoreSquads(a: Squad, b: Squad): { score: number; reasons: string[] }` | B only, but keep it pure so it's easy to test |
| B | `findMatchFor(squadId): Promise<Match \| null>` | A (squad home) |
| B | `onMatchAccepted(match: Match)` calls C's `planMeetup` | C |
| C | `planMeetup(match: Match): Promise<Meetup>` | B |
| C | `getMeetup(id): Promise<Meetup>` | A, B (rating screen) |

## How matching works (lane B, written down so A and C know what to expect)

- Only squads with `status: "ready"`, the same `mode` and the same `city` can match.
- Score out of 100:
  - Shared interests across both squads: up to 50.
  - Mutual friends: some overlap is good (people trust a group a friend knows), too much means they already know each other. 1 to 3 mutual friends scores best; 0 scores a little; more than 5, or any member already friends with someone on the other side in dating mode, scores 0 for that part. Up to 30.
  - Overlapping free time: up to 20. No overlap at all means no match.
- Club mode: one side has `clubName`, the other side doesn't. Two clubs don't get matched.
- A squad sees one match at a time. A match goes through when a majority of each squad votes yes (2 of 3). Unanswered matches expire after 48 hours.
- Never show a squad they've already met or passed on in the last 30 days.

## How meetups work (lane C)

- Venue: search Google Places near the midpoint of both squads, filtered by the activity type, open at the chosen time, rated 4.0 or higher. Cache results per city and category so we don't pay for the same search twice.
- Activity: pick from a list in `src/meetups/activities.ts` keyed by shared interests and mode (dating leans to bars, cafes and games; friends leans to climbing, bowling, food; club leans to campus spots and casual food). Templates, not an LLM.
- Time: first slot where both squads are free for at least 2 hours.
- Both squads confirm, then the shared chat opens. Reminder the day before and 2 hours before.
- Safety ships with v1: report and block on every person, and "share my meetup with a friend" which sends the venue and time to someone outside the app.
