# Security plan

Status: **plan, nothing here is built yet**. A row is done when its test exists and fails if the protection is removed. No plan makes an app fully secure. This one closes known holes and proves it with tests.

## What we protect

Appointment titles, notes and places, which can be medical. Phone numbers and passwords. When each person is away from home, and where they go.

## Protections

| Threat | Protection | Test | Turn |
|---|---|---|---|
| A user reads or changes another household's data | Row Level Security on every table, denied by default | a signed-in user of household B tries to read and write every table of household A | 1 |
| A member reads another member's private details | separate tables for details and locations, each with its own policy | a member asks the database directly for another member's title, notes and place | 1 |
| A passenger claims a ride or reserves the car by skipping the interface | the database function checks the role | a passenger calls the functions directly | 1 |
| A user gives themselves another role or household | those columns cannot be changed by users | a user updates their own profile directly | 1 |
| An invitation link is guessed, reused or forwarded | long random code, only its hash is stored, single use, expires after 7 days | a used, expired, cancelled and invented code are all refused | 1 |
| Realtime messages leak to another household | the same policies apply to realtime | a user of household B listens while household A changes | 1 |
| A secret key reaches the browser or the repository | only the public key is in the browser, and secrets stay in server settings | a search of the built files and of the Git history finds none | 1 |
| Text from a user runs as code in the page | React escapes text, and raw HTML is never inserted | a title that contains a script is shown as text | 1 |
| A pasted message gives the model instructions | the model has no tools, its output is checked against a schema, and the person confirms | messages with hidden instructions change nothing except the form's fields | 2 |
| Someone uses our server functions to spend the free quota | sign-in is required, with a limit per user | calls without sign-in and calls above the limit are refused | 2 |
| A recording is made, kept or sent without the person meaning to | the microphone opens only from the button and closes at the end, and the server stores nothing | cancelling sends no request, the microphone is off afterwards, and no table or log holds audio | 2 |
| Passwords are guessed | at least 8 characters, a limit on attempts, and one answer for every failure | repeated failures are slowed down, and an unknown number gets the same answer | 3 |
| A password reset is abused | approval, one use, 1 hour, 5 attempts, and a notification to the member | each limit is tested, and the old password works until the new one is set | 3 |
| A removed member still has access | access ends at once, also in open sessions | a removed member's open session reads nothing | 3 |

## Review in turn 3

1. Run `/security-review` on the whole project and fix every serious finding.
2. Try to break in as a stranger, as a passenger and as a removed member, against the deployed app.
3. Check the project's settings in Supabase and Netlify, and its dependencies for known holes.
4. Write the findings and what was fixed in `docs/SPIRAL.md`.

## What remains, and people should know it

- The project owner manages the Supabase project and can read all data there. Passwords are stored as hashes and cannot be read.
- A pasted message goes to Groq when the person presses "Fill in from text". The normal form never sends anything there.
- A voice recording goes to Groq when the person finishes recording. Groq says it does not keep inference data by default, but may log it for up to 30 days to investigate errors or abuse. Turning that off in the account's data controls is part of the setup in turn 2.
- Phone numbers are not verified.
- An address being checked for distance goes to OpenStreetMap Nominatim, without the person's name or the appointment's title.

## Rules until the review is finished

- Only invented people and appointments in the app.
- Two-step sign-in is on for the GitHub, Supabase and Netlify accounts.
