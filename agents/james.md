# James: auth, database, meetups, group chat, safety

Read [AGENTS.md](../AGENTS.md) first. This file is everything James (and James's coding agent) builds.

## You own

`app/(meetup)/`, `src/meetups/`, `supabase/migrations/`, and with the other two, `src/lib/db.ts` and `src/lib/auth.ts`

## You give the others

- Auth (email magic link) and the Supabase client, ready in the first hour so nobody's blocked
- The schema: every table goes through you as a migration
- `planMeetup(match: Match): Promise<Meetup>`
- `getMeetup(id): Promise<Meetup>`

## You use from the others

- Wajeeh's `getSquad` and the accepted `Match`
- Lucas's `getMember` and the UI kit
- Use `src/mocks/` until they exist

## Planning a meetup

- **Venue:** Google Places near the midpoint of both squads, filtered by the activity, open at the chosen time, rated 4.0 or higher. Cache results per city and category.
- **Activity:** pick from `src/meetups/activities.ts`, keyed by shared interests and mode. Dating leans to bars, cafes and games; friends leans to climbing, bowling and food; club leans to campus spots and casual food. Templates, no LLM.
- **Time:** the first evening both squads marked free, at least 2 hours long.
- Both squads see the plan and confirm. Anyone can suggest one swap (venue or time) before confirming.

## Group chat

- Opens for all 6 people once both squads confirm. Supabase realtime.
- Friends in common shown at the top, then the plan card (venue, activity, time, map link).
- Reminders the day before and 2 hours before.

## Safety (ships with v1)

- Report and block on every person, from the match card and the chat.
- "Share my meetup with a friend": sends the venue and time to someone outside the app.
- Never show last names, exact locations or phone numbers.

## After the meetup

- A quick rating screen (`/rate/[meetupId]`): how did it go, would you see them again. Saved for Wajeeh's scoring.

## Tasks

- [ ] Next.js + Supabase scaffold, auth, first migration (first hour)
- [ ] Tables for members, squads, friends, matches, meetups, messages, reports
- [ ] Activity list in `src/meetups/activities.ts`
- [ ] Venue search with cache
- [ ] Time picking from both squads' free evenings
- [ ] `planMeetup` and `getMeetup` with tests
- [ ] Plan screen with confirm and one swap
- [ ] Realtime group chat
- [ ] Reminders
- [ ] Report, block, share-with-a-friend
- [ ] Rating screen
