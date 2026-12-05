# AGENTS.md

How we build Flockers (Squad Swap) with three people working at the same time. Every person, and every coding agent they run, reads this before touching the repo.

## The product in one paragraph

Works like trydateme: no long profile form. Each person takes a short quiz, then has a quick back-and-forth voice chat with our ElevenLabs agent, who asks follow-up questions like a friend setting you up would. The quiz and the call together become your profile.

A squad is 3 friends (2 to 4 allowed). A squad picks a mode: **dating**, **friends** or **club**. We match it with one other squad in the same mode and the same city, using quiz answers, what people said on their call, shared interests and a small number of mutual friends. Both squads say yes, then the app picks a venue, an activity and a time, and both squads confirm. After the meetup everyone rates it, and that feeds back into matching.

## Stack (default, change it on day 1 if we agree)

- Next.js (App Router) + TypeScript, deployed on Vercel
- Supabase: Postgres, auth (email magic link), storage for photos, realtime for the squad chat
- ElevenLabs Agents (Conversational AI) for the voice chat, using the `@elevenlabs/react` SDK in the browser
- Google Places API for venues
- Vitest for unit tests, Playwright for one end-to-end happy path
- The ElevenLabs agent is the only AI in the app. Turning a call into profile fields uses the agent's built-in data collection, not a second LLM call. Matching is plain scoring code so it's cheap, fast and easy to explain.

## Who owns what

Each person owns one lane. You can read anything, but only change files in your own lane. If you need something changed in someone else's lane, ask them or open a PR and tag them.

| Lane | Owner | Owns | Folders |
|---|---|---|---|
| A. Onboarding | Person A | Sign up, the quiz, the ElevenLabs voice agent (prompt, voice, data collection fields), the post-call webhook, the profile screen | `app/(onboarding)/`, `src/onboarding/`, `agent/` |
| B. Squads + Matching | Person B | Creating a squad, inviting friends, the squad home screen, the matching pool, scoring, the match card, voting, rating after a meetup | `app/(squads)/`, `app/(match)/`, `src/squads/`, `src/matching/`, `supabase/migrations/` |
| C. Meetups | Person C | Picking a venue, activity and time, confirming, the shared chat, reminders, safety (report, block, share location with a friend) | `app/(meetup)/`, `src/meetups/` |

Shared, changed only by a PR that all three approve:

- `src/types/` (the contracts below)
- `src/lib/` (db client, auth helpers, UI primitives)
- `app/layout.tsx`, global styles, `package.json`

Person B owns the database schema. A and C send their table changes to B as a migration in a PR, so we never have two migrations fighting.

## Repo layout

```
app/
  (onboarding)/    A: /signup, /quiz, /call, /profile
  (squads)/        B: /squad/new, /squad/[id], /invite/[code]
  (match)/         B: /match, /match/[id], /rate/[meetupId]
  (meetup)/        C: /meetup/[id], /meetup/[id]/chat
  layout.tsx       shared
src/
  types/           shared contracts, see below
  lib/             shared db client, auth, ui
  onboarding/      A: quiz questions, call handling, profile building
  squads/          B
  matching/        B
  meetups/         C
  mocks/           fake squads, matches and meetups so nobody waits on anybody
agent/             A: the ElevenLabs agent's system prompt, first message and data collection fields, checked in
supabase/
  migrations/      B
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

## Plan

| Step | A. Squads | B. Matching | C. Meetups |
|---|---|---|---|
| 0. Together (first hour) | Next.js + Supabase scaffold, auth | Write `src/types/` and `src/mocks/` | Interest list, activity list, design tokens |
| 1. Build against mocks | Sign up, profile, create squad, invite link, squad home | `scoreSquads` with tests, pool query, match card, voting | Venue search + cache, time picker, confirm screen |
| 2. Wire up | Real squads in the db, `getReadySquads` | Real pool, `onMatchAccepted` calls `planMeetup` | Chat, reminders, report/block |
| 3. Demo | Seed 10 fake squads in one city | Rating after a meetup feeds the score | Share-with-a-friend, polish |

Demo flow we test end to end: three friends sign up, form a squad, get a match, 2 of 3 vote yes on both sides, a venue and time show up, both squads confirm, chat opens.

## Git rules

- Branch per feature, prefixed with your lane: `a/invite-link`, `b/score-interests`, `c/venue-search`.
- Commit small and often. One idea per commit, written as what it does: "Score mutual friends", not "updates".
- Open a PR into `main` for every branch. Someone from another lane reviews it. Keep PRs under about 300 lines.
- Never push straight to `main`, never force-push a shared branch.
- Pull `main` before you start each day and before opening a PR.
- Changes to `src/types/`, `src/lib/` or `package.json` need all three to approve.

## Rules for coding agents

If you're an AI agent working in this repo:

1. Ask which lane you're working in if the task doesn't say. Stay inside that lane's folders.
2. Don't change `src/types/` or someone else's lane. If you need to, stop and say what you'd change and why.
3. Build against `src/mocks/` until the real function exists. Don't stub another lane's code inside your own folder.
4. No LLM calls in matching or venue picking. Use scoring code, lists and templates.
5. Every scoring rule and every exported function gets a Vitest test. Run `npm test` and `npm run lint` before you commit.
6. Secrets go in `.env.local` (never committed). Add any new variable name to `.env.example`.
7. Copy in the app should sound like a person wrote it. Short, casual, no "Unlock", "Seamless", "Elevate" or emoji walls.
8. Never show a member's last name, exact location or phone number to the other squad.

## Env vars

```
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=
GOOGLE_PLACES_API_KEY=
```

## Open questions

- Names and GitHub handles for Person A, B and C.
- Web only, or do we want a mobile app (Expo) later?
- Which city we seed for the demo.
- Do we allow squads of 2 and 4, or exactly 3?
