# Lucas: the quiz, the ElevenLabs chat, the look

Read [AGENTS.md](../AGENTS.md) first. This file is everything Lucas (and Lucas's coding agent) builds.

## You own

`app/(onboarding)/`, `src/onboarding/`, `app/api/elevenlabs/`, `agent/`, `src/lib/ui/`, `public/sfx/`

## You give the others

- `getMember(id): Promise<Member>`
- `isOnboarded(memberId): Promise<boolean>`: true when the quiz is done and the chat profile is approved
- The UI kit in `src/lib/ui/`: tokens, buttons, cards, chips, the sunset background, the sound helper

## You use from the others

- Wajeeh's `getSquad` and `getCurrentMatch` for the squad home screen (use `src/mocks/` until they exist)

## The quiz (Date Drop style)

- About 30 questions, mixing values ("Would you date someone who doesn't want kids?"), habits ("Early bird or night owl?") and fun ones ("Pineapple on pizza?"). Questions live in `src/onboarding/quiz.ts` so Wajeeh can read the ids.
- Every question has three parts on one screen: your answer, which answers you'd be fine with from someone else, and how much it matters (doesn't matter, a little, somewhat, a lot). Saved as `QuizAnswer[]`.
- One question per screen, tap to answer, progress bar at the top. Let people skip and come back.
- Club mode skips the dating-only questions.

## The ElevenLabs chat

- Same agent, two ways in: hold-to-talk voice or a text box. Text is the default on desktop, voice is a big button on phones. Switching mid-chat is fine.
- The agent already knows the member's first name and quiz answers (passed as dynamic variables), so it never asks something the quiz covered. It asks what a good night out looks like, what they're into lately, what kind of people they click with, what they'd hate.
- 2 to 3 minutes, short turns, casual, never sounds like a survey. Max call length 3 minutes.
- The browser never sees our API key: `app/api/elevenlabs/signed-url` gets a signed URL and the client starts the session with `useConversation`.
- The post-call webhook (`app/api/elevenlabs/webhook`) checks the signature with `ELEVENLABS_WEBHOOK_SECRET`, reads the agent's data collection results and saves a `ChatProfile`.
- "Here's what we heard": show the profile back as a few chips and one line. The member fixes anything wrong, then `approvedByMember` flips to true.
- Keep the prompt, first message and data collection fields in `agent/` as plain files. If you change the agent in the dashboard, update these in the same PR.
- Only the member can see their own transcript.

## The look

Follow "Look and feel" in AGENTS.md: tokens, sunset gradient, light from the top right, tinted soft shadows, the listening glow that pulses with audio level, short quiet sounds with a remembered mute toggle, `prefers-reduced-motion`.

## Tasks

- [ ] Design tokens and UI kit skeleton (`src/lib/ui/`)
- [ ] Sunset background, lighting and shadow styles
- [ ] Quiz questions in `src/onboarding/quiz.ts`
- [ ] Quiz screens (answer, accept, weight) with progress and skip
- [ ] Set up the ElevenLabs agent and check `agent/` files in
- [ ] Signed URL route and chat screen (voice + text)
- [ ] Post-call webhook with signature check, saving `ChatProfile`
- [ ] "Here's what we heard" screen with editable chips
- [ ] `getMember`, `isOnboarded` with tests
- [ ] Profile screen
- [ ] Sound effects and mute toggle
- [ ] Motion polish and reduced-motion pass
