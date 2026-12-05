# Wajeeh: squads, invites, matching, voting

Read [AGENTS.md](../AGENTS.md) first. This file is everything Wajeeh (and Wajeeh's coding agent) builds.

## You own

`app/(squads)/`, `src/squads/`, `src/matching/`, `app/api/match/`

## You give the others

- `getSquad(id): Promise<Squad>`
- `getCurrentMatch(squadId): Promise<Match | null>`
- A call to James's `planMeetup(match)` the moment a match is accepted

## You use from the others

- Lucas's `getMember` and `isOnboarded`, and the quiz question ids in `src/onboarding/quiz.ts`
- James's `planMeetup` and `getMeetup`
- Use `src/mocks/` until they exist

## Squads and invites

- Create a squad: name, mode (dating, friends, club), city, club name if it's a club.
- Invite friends with a link (`/i/[code]`). Opening it works before you have an account; you sign up from there and land in the quiz.
- Joining a squad from someone's link adds both of you to each other's `friendIds`. That's how we know about social circles. Members can also add friends by username.
- A squad turns `ready` when it has 2 to 4 members, everyone `isOnboarded`, and the squad has picked at least one free evening.

## Scoring (`scoreSquads(a, b)`, pure function, fully tested)

Score out of 100:

- **Quiz, up to 55.** For each pair of people across the two squads: for every question both answered, did each person's answer land in what the other would accept, weighted by how much each said it matters. Combine both directions with a geometric mean. In dating mode, use the best one-to-one pairing between the squads. In friends and club mode, use the average of all pairs.
- **Chat profile, up to 30.** Shared interests across the squads, matching `vibe`, and how close the `idealHangout` lines are (keyword overlap, no LLM).
- **Social circles, up to 10.** 1 to 3 friends in common is best, 0 is fine, more than 5 means they already know each other. In dating mode, skip pairs where someone is already friends with someone on the other side.
- **Free time, up to 5,** and no shared evening at all means no match.
- Any `dealbreakers` hit on the other side removes the pairing.
- `reasons` are 2 or 3 short template lines from the biggest contributors ("You all said Sunday brunch is sacred").

## Finding a match (anytime)

- No schedule. When a `ready` squad taps "Find a squad", `app/api/match` scores it against every other `ready` squad in the same mode and city that doesn't already have an open match, and proposes the best one to both squads.
- A squad has at most one open match at a time. If nobody fits yet, say so and try again automatically when a new squad turns `ready`.
- Club mode: one side has `clubName`, the other doesn't. Two clubs never match.
- Never pair squads that met or passed on each other in the last 30 days.

## Voting

- Each squad sees its one match as a card: first names, photos, the reasons, friends in common.
- It goes through when a majority of each squad votes yes (2 of 3). No answer by 48 hours means it expires.
- On accept, call `planMeetup(match)`.
- After the meetup, the rating from James's screen nudges future scores for both squads.

## Tasks

- [ ] `src/types/` and `src/mocks/` with everyone in the first hour
- [ ] Create squad screen and squad home
- [ ] Invite links and join-from-link flow
- [ ] Friends from invites and add-by-username
- [ ] `scoreSquads` with tests for every rule above
- [ ] "Find a squad" route in `app/api/match`
- [ ] Match card and voting
- [ ] Call `planMeetup` on accept
- [ ] Feed ratings back into scoring
- [ ] Seed 10 fake squads in the demo city
