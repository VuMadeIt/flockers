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

## How onboarding works (lane A)

1. **Join.** You either start a squad or open a friend's invite link (lane C). The link works before you have an account, so nobody has to download anything.
2. **Quiz.** About 10 quick this-or-that questions, one per screen, tap to answer ("Night in or night out?", "Plan everything or wing it?"). Under a minute.
3. **Voice chat.** Tap the mic and talk with our ElevenLabs agent for 2 to 3 minutes. It already knows your name and quiz answers (passed in as dynamic variables), so it doesn't repeat them. It asks what the quiz can't: what a good night out looks like, what you're into lately, what you'd hate. Short turns, casual, and you can interrupt it.
4. **Here's what we heard.** The post-call webhook gives us the agent's data collection results. We turn them into a `CallProfile`, show it back as a few chips and one line, and you fix anything wrong before it counts.
5. **Connect Instagram** (lane B), then pick a mode and you're in the pool.

Notes:

- The browser never sees our API key. `app/api/elevenlabs/signed-url` gets a signed URL for our agent, and the client starts the session with it through `useConversation`.
- Check the webhook signature with `ELEVENLABS_WEBHOOK_SECRET` before trusting anything in it.
- Max call length is 3 minutes, to keep costs down.
- The agent's prompt, first message and data collection fields live in `agent/` as plain files. If you change the agent in the ElevenLabs dashboard, update these files in the same PR.
- Only the member can see their own transcript. The other squad sees chips, never the transcript or audio.
- Always offer "type instead" for people who can't talk out loud right now.

## How the social graph works (lane B)

The point is to only match squads that are connected through people they already know.

1. A member enters their Instagram handle. HikerAPI pulls their followers and following. Mutual follows are "people you might know".
2. They tick which of those they actually know. Only ticked people become `confirmed_friend` edges. A mutual follow alone is a guess.
3. Two squads are connected if any member of one has a confirmed friend or mutual follow on the other side, or if they share a friend in common. Never go further than 2 steps (friend of a friend).
4. If someone's account is private or the data comes back thin, fall back to Apify, then to friends they add by hand.

Limits, so a demo doesn't cost us a fortune:

- At most 3 friends' networks explored per member, picked by how well they overlap with the squad's interests.
- Cache every Instagram response for 24 hours in Supabase. Never fetch the same account twice in a day.
- Seed the demo with cached data from the three of us and a few friends who said yes. The live demo never depends on a fresh API call.
- Only use public data, only for people who connected their own account or who are 1 step from someone who did. Don't guess anything sensitive (religion, health, sexuality) from posts. Delete someone's data when they ask.
- The other squad never sees anyone's Instagram handle until both squads say yes.

## How matching works (lane B)

- Only squads with `status: "ready"`, the same `mode`, the same `city`, and at least one friend in common can match. No total strangers.
- Score out of 100:
  - Shared interests across both squads (from the quiz and the call): up to 30.
  - Quiz answers: how often members on each side picked the same option, plus `vibe` from the call. Up to 25.
  - Mutual friends: 1 to 3 in common scores best. More than 5 means they basically know each other already. In dating mode, skip any pair where someone is already a confirmed friend of someone on the other side. Up to 25.
  - Overlapping free time: up to 20. No overlap at all means no match.
  - Any `dealbreakers` hit on the other side removes the match.
- Take the top 5 by score and send them to Claude once, with the scores, interests and call chips. It picks the best one and writes one casual line on why ("You're all climbers and Sam knows both of you"). Cache that per squad pair. If the call fails, use the top score and a template line.
- Club mode: one side has `clubName`, the other side doesn't. Two clubs don't get matched.
- A squad sees one match at a time. A match goes through when a majority of each squad votes yes (2 of 3). Unanswered matches expire after 48 hours.
- Never show a squad they've already met or passed on in the last 30 days.

## How meetups work (lane C)

- Venue: search Google Places near the midpoint of both squads, filtered by the activity type, open at the chosen time, rated 4.0 or higher. Cache results per city and category.
- Activity: pick from a list in `src/meetups/activities.ts` keyed by shared interests and mode (dating leans to bars, cafes and games; friends leans to climbing, bowling, food; club leans to campus spots and casual food). No LLM.
- Time: first slot where both squads are free for at least 2 hours.
- Both squads confirm, then the shared chat opens with the mutual friends shown at the top. Reminder the day before and 2 hours before.
- Safety ships with v1: report and block on every person, and "share my meetup with a friend" which sends the venue and time to someone outside the app.

## Look and feel (lane A sets it, everyone follows it)

2D, cozy and warm, like a small hand-drawn world rather than a dating app. References: Animal Crossing's softness, Untitled Goose Game's playful characters, a lake at sunset. Keep the UI around it minimal: a narrow left rail, panels that slide in, lots of breathing room.

Palette (tokens in `src/lib/ui/tokens.ts`, never hard-code a hex anywhere else):

| Token | Hex | Use |
|---|---|---|
| `cream` | `#F6F0E3` | Page background, cards |
| `apricot` | `#F2B99A` | Primary buttons, highlights |
| `rose` | `#DDA7A9` | Dating mode, hearts, votes |
| `lavender` | `#B6AECF` | Friends mode, secondary surfaces |
| `teal` | `#78A9AD` | Club mode, links, active states |
| `deep` | `#527C8D` | Text on light backgrounds, headers |
| `sage` | `#A3B99A` | Success, "ready" states |
| `moss` | `#718B70` | Borders, quiet text |

Lighting matters. Treat every screen like the same sunset:

- Background is a soft gradient from apricot at the top to lavender at the bottom, with a faint warm glow behind whatever's important.
- Light always comes from the top right. Shadows fall bottom left, soft and tinted (`deep` at low opacity), never pure black.
- Characters and cards get a thin warm rim of light on their top-right edge.
- When the voice agent is listening, the glow behind it gently pulses with the audio level.
- A match arriving brightens the whole scene for a moment, like the sun coming out.

Sound matters too (Howler.js, files in `public/sfx/`):

- A soft tap on every quiz answer, a little pop when a chip appears on "here's what we heard".
- A friendly chime when the agent starts and stops listening.
- A happy two-note sound when a match arrives, and a softer one when someone votes yes.
- A mute toggle in the corner that's remembered, and sound stays off until the first tap (browsers block autoplay anyway).
- Keep every sound under a second and quiet. Nothing that would embarrass someone in a lecture hall.

Motion: things ease in, nothing snaps. Respect `prefers-reduced-motion` by turning off pulses and bounces.

## Plan

| Step | A. Lucas | B. Wajeeh | C. James |
|---|---|---|---|
| 0. Together (first hour) | Design tokens, UI kit skeleton | Write `src/types/` and `src/mocks/` | Next.js + Supabase scaffold, auth, first migration |
| 1. Build against mocks | Quiz screens, ElevenLabs agent set up, call screen with signed URL | Test HikerAPI on our 3 accounts first (does it return full lists and bios?), then the import + cache | Invite links, join-from-link page, squad screen data |
| 2. Wire up | Post-call webhook, "here's what we heard", squad creation | Friend confirmation, `scoreSquads` with tests, Claude rerank, match card, voting | Venue search, time picker, confirm, realtime chat |
| 3. Polish + demo | Lighting, sound, motion, type-instead fallback | Seed cached graph data, rating feeds the score | Reminders, report/block, share-with-a-friend |

Demo flow we test end to end: three friends join from one invite link, each does the quiz and a voice chat, they connect Instagram, get matched with a squad they share a friend with, 2 of 3 vote yes on both sides, a venue and time show up, both squads confirm, chat opens.

For the pitch: show the voice chat live, show the moment the match arrives with who you have in common, and end on the meetup card.

## Git rules

- Branch per feature, prefixed with your lane: `a/quiz-screens`, `b/hikerapi-import`, `c/invite-links`.
- Commit small and often. One idea per commit, written as what it does: "Score mutual friends", not "updates".
- Open a PR into `main` for every branch. Someone from another lane reviews it. Keep PRs under about 300 lines.
- Never push straight to `main`, never force-push a shared branch.
- Pull `main` before you start each day and before opening a PR.
- Changes to `src/types/`, `src/lib/db.ts`, `src/lib/auth.ts` or `package.json` need all three to approve.

## Rules for coding agents

If you're an AI agent working in this repo (Claude Code reads this too, so a `CLAUDE.md` symlink points here):

1. Ask which lane you're working in if the task doesn't say. Stay inside that lane's folders.
2. Don't change `src/types/` or someone else's lane. If you need to, stop and say what you'd change and why.
3. Build against `src/mocks/` until the real function exists. Don't stub another lane's code inside your own folder.
4. AI calls are limited to the ElevenLabs agent and the single Claude rerank in matching. No other LLM calls. Use scoring code, lists and templates.
5. Every scoring rule, every API limit and every exported function gets a Vitest test. Run `npm test` and `npm run lint` before you commit.
6. Respect the social graph limits above. Any new HikerAPI or Apify call goes through the cache in `src/graph/`.
7. Use the tokens and components in `src/lib/ui/`. No new colours, fonts or shadows without Lucas.
8. Secrets go in `.env.local` (never committed). Add any new variable name to `.env.example`.
9. Copy in the app should sound like a person wrote it. Short, casual, no "Unlock", "Seamless", "Elevate" or emoji walls.
10. Never show a member's last name, Instagram handle, exact location or phone number to the other squad before both sides say yes, and never their location or phone number at all.

## Env vars

```
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=
ELEVENLABS_API_KEY=
ELEVENLABS_AGENT_ID=
ELEVENLABS_WEBHOOK_SECRET=
HIKERAPI_KEY=
APIFY_TOKEN=
ANTHROPIC_API_KEY=
GOOGLE_PLACES_API_KEY=
```

## Open questions

- Is the mascot still a goose? If so, each squad could show up as its own little flock, which fits the name.
- Which city we seed for the demo.
- Which ElevenLabs voice, and does the agent have a name and personality?
- Do we allow squads of 2 and 4, or exactly 3?
