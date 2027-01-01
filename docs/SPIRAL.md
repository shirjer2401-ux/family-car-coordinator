# Spiral log

One entry per turn, written while the work happens.

## Before turn 1

- The lecturer approved the brief.
- Turning the brief into a specification exposed 6 open decisions, listed in `docs/SPEC.md`.
- Two changes from the turn plan suggested in the brief. The atomic claim moves from turn 3 to turn 1, because "I'll take it" is unsafe without it. The first deployment also moves to turn 1, so that deployment problems appear early.

### 28 to 31 December 2026: decisions

- The owner decided the 6 open questions. All proposals were accepted.
- The decision on privacy changed the data model. Hiding only the title and notes is not possible with row policies on one table, so `appointments` was split into three.
- The owner asked for Hebrew and English instead of one language. Stored notification sentences would freeze the sender's language, so notifications now store a type and data.
- A second reading of the lecturer's approval showed a gap. He asked to notify "the other family members" of a move or cancellation, and the framing said only "the family members affected". The framing was corrected.
- Work started later than planned. The repository was opened on 31 December, although the framing and draft specification date from 24 December.
- The owner reviewed the sketches and asked to enter a clinic by name instead of a street. The planned list of walkable places became a list of all saved places.
- The owner asked why joining needs four fields. It became an invitation link and two short steps, and the sketches got the missing sign-in page.
- The owner pointed out that some family members have no email address. Sign-in changed from email to a phone number and password, without SMS. A username was considered first, but a phone number is easier to remember. This removes automatic password reset, so the household creator can reset a member's password.
- The owner improved the password reset: the member asks from the sign-in page, and the household creator approves and passes on a temporary password. The approval step was added so that a stranger's request changes nothing.
- The owner asked what comes after setting up a household. The sketches had no answer. They now show setup, invitations and the empty home page, and `households` got the missing `created_by`.
- The two joining steps became one page again. The invitation now fills in the name, so the owner saw that a page with one field was no longer needed.
- The owner asked for a way to keep the car longer when nobody needs it next. It is specified as extending a running reservation, and it goes to turn 3 because it is not one of the five approved checks.
- The owner added returning the car early, next to extending it.
- The owner saw that many saved places would push the rest of the form off the screen. The form now shows two recent places and finds the others by typing.
- The full list of places first opened inside the form and pushed it down. The owner preferred a window over the form with search, which leaves more room for the list.
- The owner asked for a page to manage saved places. Adding it showed that settings had no sketch either, so both were added.
- The owner wanted the app to find the clinic's message among the phone's SMS. A web app cannot read SMS, so the closest safe flow was specified: copy the message and paste it with one button. Asking for the health fund was dropped because it was only needed for filtering messages.
- The owner wants to enter appointments for family members. This needed `created_by` on appointments and one exception to the privacy rule, so it went into turn 1 before the tables exist.
- The owner wants to keep the car after an appointment. The travel margin after it became the question "When is the car back?".
- Reviewing the message page showed that wrong details could not be corrected there. It now leads to the filled-in form.
- After several additions the owner found the appointment form too long. It now shows the essentials, and opens the rest when asked.
- The owner asked for the conflict warning as a window. It opens on save and offers the two ways out, instead of a disabled button at the bottom of the form.
- The owner asked when the data would be secured. The answer became `docs/SECURITY.md`, where every protection has a turn and a test. Settings also got changing a password, removing a member and deleting an account, for turn 3.
- The owner removed the short warning line from the form, so the conflict appears only in the window on save.
- The owner noticed that walking distance differs between family members. A shared mark would have left a parent without a ride, so the mark and the distance became personal. Check 1 in the framing was refined to match.
- The owner said that distances in metres mean little to some family members. The app now shows walking minutes first.
- The owner asked for a driving car as the app's waiting animation.
- The owner asked how a ride request appears and how the other driver learns that it was taken. The sketches showed only the notifications page, so the strip, the unread number and both drivers' views were added.
- Following a claim from start to end showed that a driver could not give a ride back. That was added to turn 1, with the passenger's view of each change.
- The passenger's page listed times without days. The sketch now groups them by day.
- The owner could not find the request for a moved appointment. Its notification had no "I'll take it" button in the sketch, so every notification of a pending ride now has one.
- The owner asked what "Invite the family" on the first home page meant. The button and its page are now called "Add family members".
- The owner noticed that the appointments page gets long. The sketch put "Add appointment" after the last one, so the button now stays in place and ended appointments leave the list. The owner also wants a row of days that jumps to a date. It is planned for turn 3, because turn 1 is already full.
- The owner asked to choose a day on the car page. The phone sketch showed only today, so there was no way to check the car before booking another day. This is in turn 1.
- The owner asked to speak an appointment instead of typing it. The phone's keyboard already does this, so the page only points to it. Spoken text says "tomorrow" and "at eight", so the specification now says how dates are worked out and when the app asks.
- The owner changed the Hebrew wording for who is driving, so that it uses the same words as the button that claims a ride.
- The owner tried dictating with the phone's keyboard in Hebrew. It works, but the owner still wants a record button in the app. It moved from the ideas to turn 2, with a test of Hebrew recordings before it is built.
- The owner asked why the loading page had a save button. Two examples shared one sketch, so the saving car moved to the form where it belongs.
- The owner asked to choose times on a wheel, like an alarm clock. The sketch now also checks the conflict against the chosen hours.
- The owner noticed that the notifications page had no sketch for a computer. It was only described in words, so it was drawn.
