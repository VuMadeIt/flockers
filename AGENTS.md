# AGENTS.md

How we build Flockers (Squad Swap) for HackAI with three people working at the same time. Every person, and every coding agent they run, reads this before touching the repo.

## The product in one paragraph

Two friend groups meet each other instead of one person meeting one person. Three friends sign up as a squad. Nobody fills out a profile: each person takes a short quiz, then has a quick back-and-forth voice chat with our ElevenLabs agent, like trydateme. We look at who you already know on Instagram and only match you with squads that are a friend or two away from you, never complete strangers. That's the HackAI theme: reaching new people through the people you already know. Both squads say yes, the app picks a venue, an activity and a time, and a group chat opens. It works for **dating**, **friends** and **club** recruiting.

## Team

| Person | GitHub | Lane |
|---|---|---|
| Lucas | [@VuMadeIt](https://github.com/VuMadeIt) | A. Onboarding + look |
| Wajeeh | [@wajeeh-alam](https://github.com/wajeeh-alam) | B. Social graph + matching |
| James | [@jameshjs](https://github.com/jameshjs) | C. Invites, meetups + chat |

Each of us owns a whole feature, front to back. Build the frontend yourself, since that's what judges see. Hand the backend to coding agents and review what they write.

## Stack

- Next.js (App Router) + TypeScript, deployed on Vercel. A mobile-friendly web app, no native app.
- Supabase: Postgres, auth (email magic link), storage for photos, realtime for chat
- ElevenLabs Agents for the voice chat, using `@elevenlabs/react` in the browser
- HikerAPI for Instagram followers, following and public bios. Apify is the fallback if HikerAPI is missing data.
- Claude (Anthropic TypeScript SDK) for one short rerank of the best candidate squads. That's the only LLM call we make ourselves.
- Google Places API for venues
- Vitest for unit tests, Playwright for one end-to-end happy path
- 2D only, no 3D. CSS, SVG and Framer Motion for animation, Howler.js for sound.

## Who owns what

You can read anything, but only change files in your own lane. If you need something changed in someone else's lane, ask them or open a PR and tag them.

| Lane | Owns | Folders |
|---|---|---|
| A. Onboarding + look (Lucas) | The quiz, the ElevenLabs voice agent, the "here's what we heard" screen, the profile, creating a squad, the design system, lighting and sound | `app/(onboarding)/`, `src/onboarding/`, `agent/`, `app/api/elevenlabs/`, `src/lib/ui/`, `public/sfx/` |
| B. Social graph + matching (Wajeeh) | Connecting Instagram, finding mutual follows, confirming real friends, the matching pool, scoring, the Claude rerank, the match card, voting, ratings after a meetup | `app/(match)/`, `src/graph/`, `src/matching/`, `app/api/graph/` |
| C. Invites, meetups + chat (James) | Auth, the database schema, squad invite links that work before you sign up, picking a venue, activity and time, confirming, realtime chat, reminders, safety | `app/(invite)/`, `app/(meetup)/`, `src/invites/`, `src/meetups/`, `supabase/migrations/` |

Shared, changed only by a PR that all three approve:

- `src/types/` (the contracts below)
- `src/lib/db.ts`, `src/lib/auth.ts`
- `app/layout.tsx`, `package.json`

James owns the schema. Lucas and Wajeeh send their table changes to him as a migration in a PR, so we never have two migrations fighting. Lucas owns the UI kit in `src/lib/ui/`; everyone uses it instead of styling things from scratch.

## Repo layout

```
app/
  (onboarding)/    A: /quiz, /call, /profile, /squad/new, /squad/[id]
  (match)/         B: /connect (Instagram), /match, /match/[id], /rate/[meetupId]
  (invite)/        C: /i/[code] (join a squad from a link), /signup
  (meetup)/        C: /meetup/[id], /meetup/[id]/chat
  api/elevenlabs/  A: signed-url/ (starts a call), webhook/ (post-call results)
  api/graph/       B: import/ (pull Instagram data), match/ (run matching)
  layout.tsx       shared
src/
  types/           shared contracts, see below
  lib/             shared db client and auth; ui/ is A's design system
  onboarding/      A: quiz questions, call handling, profile building
  graph/           B: HikerAPI + Apify clients, mutual follows, cache
  matching/        B: scoring, rerank, pool
  invites/         C
  meetups/         C
  mocks/           fake members, squads, matches and meetups so nobody waits on anybody
agent/             A: the ElevenLabs agent's prompt, first message and data collection fields, checked in
public/sfx/        A: sound effects
supabase/
  migrations/      C
tests/
  e2e/             one full flow, shared
```

## Contracts (write these first, together)

These types and functions are how the three lanes talk to each other. We agree on them in the first hour and put them in `src/types/`. After that, each lane builds against `src/mocks/` and we swap in the real thing when it's ready.

```ts
// src/types/index.ts
export type Mode = "dating" | "friends" | "club";

export interface Member {
  id: string;
  name: string;                 // first name only, ever, to other squads
  age: number;
  photoUrl: string;
  instagram?: string;           // handle, only if they connected it
  friendIds: string[];          // confirmed friends (Member ids or ExternalProfile ids)
  quiz: QuizAnswers;
  call?: CallProfile;           // missing until they've done the voice chat
}

export type QuizAnswers = Record<string, string>;   // questionId -> optionId, questions in src/onboarding/quiz.ts

export interface CallProfile {
  conversationId: string;       // ElevenLabs conversation id
  interests: string[];          // mapped onto the fixed list in src/lib/interests.ts
  vibe: "chill" | "loud" | "mix";
  idealHangout: string;         // "Board games and a cheap dinner"
  dealbreakers: string[];
  approvedByMember: boolean;    // they saw "here's what we heard" and said it's right
}

// Someone we know about from Instagram who may not be on Flockers yet
export interface ExternalProfile {
  id: string;
  platform: "instagram";
  username: string;
  bio?: string;
  fetchedAt: string;
}

export interface SocialEdge {
  fromId: string;
  toId: string;
  kind: "mutual_follow" | "confirmed_friend";   // a mutual follow is a guess, a confirmed friend is real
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
  reasons: string[];            // "You both love bouldering", "Sam knows both of you"
  mutualFriends: string[];      // who connects the two squads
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
| A | `getMember(id): Promise<Member>` | B, C |
| A | `isOnboarded(memberId): Promise<boolean>` (quiz done, call approved) | B (a squad is only `ready` when everyone is onboarded) |
| A | `getSquad(id): Promise<Squad>` | B, C |
| B | `getReadySquads(mode, city): Promise<Squad[]>` | B |
| B | `mutualFriends(squadA, squadB): Promise<string[]>` | B, C (the chat shows who you have in common) |
| B | `findMatchFor(squadId): Promise<Match \| null>` | A (squad home) |
| B | `onMatchAccepted(match)` calls C's `planMeetup` | C |
| C | `createInvite(squadId): Promise<{ url: string }>` | A (squad screen) |
| C | `planMeetup(match: Match): Promise<Meetup>` | B |
| C | `getMeetup(id): Promise<Meetup>` | A, B (rating screen) |
