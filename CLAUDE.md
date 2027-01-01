# Family Appointments & Car Coordinator

A web app where one household coordinates appointments and a single shared car.

Read `FRAMING.md` for the problem and definition of done, and `docs/SPEC.md` for current behavior. If code and specification disagree, stop and ask.

## State

No application code yet. Turn 1 is specified in `docs/SPEC.md`, and the page sketches are in `design/`.

## Stack

- React, TypeScript and Vite, deployed on Netlify
- Supabase for the database, sign-in and realtime
- Groq for text extraction and speech-to-text, and OpenStreetMap Nominatim for addresses, all called only from the server (turn 2)
- Free tiers only
- Interface in Hebrew and English, phone first. No text is written directly in a component.

## Way of working

- Commit before every agent run. One change per commit, with a message that says what changed.
- Never rewrite, backdate or squash history.
- Build only what the current turn specifies. Put new ideas in the specification first.
- No gate, no merge: every rule in the definition of done needs a test that fails when the rule is broken.
- Never weaken or skip a test to make it pass.
- Update this file, the specification and `docs/SPIRAL.md` as part of the work, not afterwards.

## Limits

- Permissions, conflicts and claims are enforced in the database. Interface checks are only for convenience.
- Follow `docs/SECURITY.md`. A protection counts only when its test exists.
- Database changes go through migration files.
- Never commit keys, `.env` files, real names, real addresses or real appointments. This repository is public.
- Ask before adding a dependency, changing a security policy or deploying.

## Agents

- **Backend agent:** migrations, security policies, database functions, server functions and their tests.
- **Frontend agent:** pages, components, translations and their tests. Follows `design/`. Does not edit migrations.
- Agree on the database functions and types in the specification before the two work in parallel.

## Tools

Each extra tool uses context and widens permissions, so the list stays short. Ask before connecting a new one.

- `/code-review` before closing a turn, `/security-review` in turn 3, `/run` to see the app working.
- Supabase MCP (planned, turn 1): development project with invented data only, read-only. Changes still go through migrations.
- Playwright MCP (planned, turn 1): checking pages in a browser.
