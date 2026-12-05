# AGENTS.md

Shared rules for building Flockers (Squad Swap) with three people at the same time. Every person, and every coding agent they run, reads this file first, then their own file:

| Person | GitHub | Their file | Builds |
|---|---|---|---|
| Lucas | [@VuMadeIt](https://github.com/VuMadeIt) | [agents/lucas.md](agents/lucas.md) | The quiz, the ElevenLabs chat, the look (UI kit, lighting, sound) |
| Wajeeh | [@wajeeh-alam](https://github.com/wajeeh-alam) | [agents/wajeeh.md](agents/wajeeh.md) | Squads, invites, matching, voting |
| James | [@jameshjs](https://github.com/jameshjs) | [agents/james.md](agents/james.md) | Auth, database, meetups (venue, activity, time), group chat, safety |

To start your agent: "Read AGENTS.md and agents/<your name>.md, then do the next unchecked task."

## The product

Instead of one person meeting one person, two friend groups meet each other. Three friends sign up as a squad, and the app finds a squad that fits, picks a venue and a shared activity, and opens a group chat. Meeting is less awkward with your friends there. It works for **dating**, **friends** and **club** recruiting.

What we match on, in order of weight:

1. **The quiz.** Each person answers questions, says which answers they'd be happy with from someone else, and how much each one matters.
2. **The ElevenLabs chat.** A 2 to 3 minute back-and-forth with our agent, by voice or by typing. It picks up what a quiz can't: interests, vibe, ideal hangout, dealbreakers.
3. **Overlapping social circles.** A friend or two in common inside the app is a small bonus.
4. **Free time.** Both squads need a shared evening, or there's no match.

Squads can look for a match whenever they want. Tap "Find a squad" and you get the best fit that's free right now.

## Stack

- Next.js (App Router) + TypeScript on Vercel. A mobile-friendly web app, no native app.
- Supabase: Postgres, auth (email magic link), storage for photos, realtime for chat
- ElevenLabs Agents for the chat, using `@elevenlabs/react` (voice and text-only)
- Google Places API for venues
- Vitest for unit tests, Playwright for one end-to-end happy path
- 2D only. CSS, SVG and Framer Motion for animation, Howler.js for sound.
- No other AI. The ElevenLabs agent is the only model we pay for. Matching, venues and activities are plain code, lists and templates.

## Who can touch what

You can read anything, but only change your own folders (listed in your file). If you need something changed elsewhere, ask the owner in the group chat.

Shared, changed only after all three agree in the group chat:

- `src/types/` (the contracts below)
- `src/lib/db.ts`, `src/lib/auth.ts`
- `app/layout.tsx`, `package.json`, this file

James owns the schema: send him table changes as a migration file and he commits it. Lucas owns the UI kit in `src/lib/ui/`: use it instead of styling from scratch.

## Repo layout

```
app/
  (onboarding)/    Lucas: /quiz, /chat, /profile
  (squads)/        Wajeeh: /squad/new, /squad/[id], /i/[code] (join from invite), /match, /match/[id]
  (meetup)/        James: /signup, /meetup/[id], /meetup/[id]/chat, /rate/[meetupId]
  api/elevenlabs/  Lucas: signed-url/, webhook/
  api/match/       Wajeeh: finds the best squad for you right now
  layout.tsx       shared
src/
  types/           shared contracts
  lib/             shared db and auth; ui/ is Lucas's UI kit
  onboarding/      Lucas
  squads/          Wajeeh
  matching/        Wajeeh
  meetups/         James
  mocks/           fake members, squads, matches and meetups so nobody waits on anybody
agent/             Lucas: the ElevenLabs agent's prompt, first message, data collection fields
public/sfx/        Lucas
supabase/
  migrations/      James
tests/e2e/         shared
agents/            one file per person
```

## Contracts (write these first, together)

Agree on these in the first hour and put them in `src/types/index.ts`. Then everyone builds against `src/mocks/` until the real function exists.

```ts
export type Mode = "dating" | "friends" | "club";

export interface QuizAnswer {
  questionId: string;           // questions live in src/onboarding/quiz.ts
  mine: string;                 // optionId I picked
  accept: string[];             // optionIds I'd be happy with from someone else
  weight: 0 | 1 | 5 | 25;       // doesn't matter, a little, somewhat, a lot
}

export interface ChatProfile {
  conversationId: string;       // ElevenLabs conversation id
  interests: string[];          // mapped onto the fixed list in src/lib/interests.ts
  vibe: "chill" | "loud" | "mix";
  idealHangout: string;         // "Board games and a cheap dinner"
  dealbreakers: string[];
  approvedByMember: boolean;    // they saw "here's what we heard" and said it's right
}

export interface Member {
  id: string;
  firstName: string;            // only the first name is ever shown to other squads
  age: number;
  photoUrl: string;
  friendIds: string[];          // other members they know in the app
  quiz: QuizAnswer[];
  chat?: ChatProfile;           // missing until they've done the chat
}

export interface Squad {
  id: string;
  name: string;
  mode: Mode;
  city: string;
  memberIds: string[];          // 2 to 4, usually 3
  clubName?: string;            // only for mode "club"
  availability: TimeSlot[];     // evenings the whole squad is free
  status: "forming" | "ready" | "matched" | "paused";
}

export interface TimeSlot { start: string; end: string }   // ISO strings

export interface Match {
  id: string;
  squadA: string;
  squadB: string;
  score: number;                // 0 to 100
  reasons: string[];            // "You all said Sunday brunch is sacred", "Sam knows both of you"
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

Functions each person exposes:

| Owner | Function | Used by |
|---|---|---|
| Lucas | `getMember(id): Promise<Member>` | Wajeeh, James |
| Lucas | `isOnboarded(memberId): Promise<boolean>` (quiz done, chat approved) | Wajeeh |
| Wajeeh | `getSquad(id): Promise<Squad>` | Lucas, James |
| Wajeeh | `getCurrentMatch(squadId): Promise<Match \| null>` | Lucas (squad home), James |
| Wajeeh | calls `planMeetup(match)` when a match is accepted | James |
| James | `planMeetup(match: Match): Promise<Meetup>` | Wajeeh |
| James | `getMeetup(id): Promise<Meetup>` | Wajeeh (ratings feed future matches) |

The full flow we demo: three friends join from one invite link, each does the quiz and the chat, they tap "Find a squad" and get one, 2 of 3 vote yes on both sides, a venue, activity and time show up, both squads confirm, the group chat opens.

## Look and feel (Lucas sets it, everyone follows it)

2D, cozy and warm, like a small hand-drawn world rather than a dating app. References: Animal Crossing's softness, playful hand-drawn characters, a lake at sunset. Keep the UI around it minimal: a narrow left rail, panels that slide in, lots of breathing room.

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

## Git rules

We all work on one branch: `main`. No feature branches, no PRs.

- Commit for every step. One idea per commit, written as what it does: "Score quiz answers", not "updates".
- Commit with your own name and the email on your GitHub account (`git config user.email`), so every commit shows up as yours on GitHub.
- Pull before you start and before every push: `git pull --rebase origin main`, then `git push origin main`.
- If the rebase hits a conflict in someone else's folder, stop and ask them. Don't resolve it for them.
- Never force-push, and never rewrite commits that are already on `main`.
- Keep `main` working: run `npm test` and `npm run lint` before you push.

## Rules for coding agents

If you're an AI agent working in this repo (`CLAUDE.md` points here too):

1. Read your person's file in `agents/`. If you don't know whose work this is, ask before changing anything.
2. Only change that person's folders. Don't change `src/types/` or someone else's folders. If you need to, stop and say what you'd change and why.
3. Build against `src/mocks/` until the real function exists. Don't copy someone else's code into your folder.
4. The ElevenLabs agent is the only AI. No other LLM calls anywhere.
5. Every scoring rule and every exported function gets a Vitest test. Run `npm test` and `npm run lint` before you commit.
6. Use the tokens and components in `src/lib/ui/`. No new colours, fonts or shadows without Lucas.
7. Secrets go in `.env.local` (never committed). Add any new variable name to `.env.example`.
8. Copy in the app should sound like a person wrote it. Short, casual, no "Unlock", "Seamless", "Elevate" or emoji walls.
9. Never show a member's last name, exact location or phone number to the other squad.
10. When you finish a task in your person's file, tick it off in the same commit.

## Env vars

```
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=
ELEVENLABS_API_KEY=
ELEVENLABS_AGENT_ID=
ELEVENLABS_WEBHOOK_SECRET=
GOOGLE_PLACES_API_KEY=
```

## Open questions

- Which city we seed for the demo.
- Which ElevenLabs voice, and does the agent have a name and personality?
- Do we allow squads of 2 and 4, or exactly 3?
