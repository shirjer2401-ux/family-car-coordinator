# Specification

Status: **turn 1 specified, not built**. The project owner decided the open questions between 28 and 31 December 2026. The reasons are under "Decisions".

## Turns of the spiral

| Turn | Scope | Target | Status |
|---|---|---|---|
| 1 | Sign-in, household, two languages, manual appointments, car reservations, conflicts, atomic claim, giving up a ride, move and cancel, notifications, first deployment | 6 January 2027 | specified |
| 2 | Saved places, distance check, free-text extraction | 11 January 2027 | not started |
| 3 | Race tests on the deployed app, edge cases, extending and returning, password reset and change, removing members, deleting an account, security review, interface polish, merge readiness | 17 January 2027 | not started |

Submission is due on 18 January 2027. Each turn ends with an entry in `docs/SPIRAL.md`: what was specified, what the checks showed, and what changed in this file as a result.

The five checks in `FRAMING.md` come first. If time runs short, polish and optional ideas are dropped, and tests and documentation are not.

## Data model

- `households`: id, name, manager_id, home_lat, home_lng
- `profiles`: id, household_id, full_name, role (`driver`, `passenger`), language (`he`, `en`), walk_limit_m (1500 by default)
- `household_invites`: id, household_id, name, role, code_hash, expires_at, used_at
- `places`: id, household_id, name, address, lat, lng
- `place_walkers`: place_id, profile_id
- `appointments`: id, household_id, owner_id, created_by, start_time, end_time, needs_car, status (`scheduled`, `cancelled`)
- `appointment_details`: appointment_id, title, notes
- `appointment_locations`: appointment_id, location, lat, lng
- `car_reservations`: id, household_id, appointment_id (nullable), driver_id (null while pending), status (`pending`, `claimed`, `blocked`, `cancelled`), start_time, end_time
- `notifications`: id, household_id, recipient_id, reservation_id (nullable), type, data, is_read, created_at

This differs from the approved brief in four places:

- Title, notes and location moved out of `appointments`. Row Level Security filters rows and not columns, so fields with different readers need their own tables.
- `notifications.message` became `type` and `data`. The text is produced when it is shown, so each recipient reads it in their own language.
- `household_invites` and `profiles.language` are new.
- `walkable_places` became `places`, so one list holds every place the family returns to, near or far. `place_walkers` says who can walk to each one.

## Rules the database enforces

Threats, protections and their tests are in `docs/SECURITY.md`.

- Row Level Security is on for every table.
- Two reservations with status `blocked` or `claimed` cannot overlap in one household. A constraint refuses the overlap, not a check in the interface.
- A claim is one conditional update that succeeds only while the ride is `pending`.
- An appointment, its reservation and its notifications change in one transaction.
- Users cannot change their own `role` or `household_id`.
- Only a driver can hold a reservation or claim a ride.

## Decisions

1. **Joining a household.** The first user creates the household and chooses their own role in it. They then create one invitation per person, for a driver or a passenger, and send it as a link. The person gets the role of the invitation. A free choice would bypass the passenger restrictions. An invitation works once and expires after 7 days, because a link can be forwarded. Someone without the link can type its code. Joining takes one page: the name, already filled in from the invitation, a phone number and a password.
   - Setting up a household: phone number and password, then the household's name, one's own name and role, then the page for inviting the family. Inviting can be skipped and stays available in settings.
   - Only the person who created the household can invite, see waiting invitations and cancel them.
   - A link is shown once, when it is created, because only the hash of its code is stored. "New link" on a waiting invitation creates another code and cancels the old one.
   - An invitation carries the invited person's name, which they can correct when they join.
   - The home address is asked for in turn 2, when the distance check needs it.
2. **Statuses.** `blocked` is a driver's own use of the car. `claimed` is a passenger's ride that a driver took.
3. **Pending rides.** A pending ride does not hold the car. The conflict check runs when a driver claims it. If the car is taken by then, the claim is refused with a reason and the ride stays pending.
4. **Length of a reservation.** For an appointment, the car is held from before its start until the driver brings it back. The travel time before is 30 minutes by default and can be edited. For the return, the driver chooses one of three:
   - after the appointment, which is its end plus 30 minutes, and is the default
   - another time, not before the appointment ends
   - the end of the day, which is midnight in Israel time

   The overlap constraint applies to the whole period, and the form shows how late the car is free. A pending ride in that period gives a warning, as in decision 13. A passenger is not asked about the return. A ride is held from 30 minutes before the appointment to 30 minutes after it.

   A reservation without an appointment uses exactly the times entered.
5. **Moving an appointment.**
   - A claimed ride returns to `pending` and the drivers are asked again, because the driver agreed to the old time.
   - A driver's own appointment cannot move into a time when the car is taken.
   - A passenger can move into such a time, but sees a warning, since a pending ride does not hold the car.
6. **Who is told about a move or a cancellation.** Every other member of the household, as the lecturer asked, including when no car was involved. The notification names the owner and the time, never the title.
7. **Privacy inside the household.** Other members see the time, the owner and whether the car is needed. Only the owner sees the title and notes, since these can be medical. The one exception is an appointment that someone else entered for them, see decision 16. Drivers also see the location of a passenger's appointment that needs a ride. The name of a place can reveal the kind of treatment, and the form says that drivers will see the place.
8. **Languages.** The interface is in Hebrew and English. A user switches on the sign-in page or in settings, and the choice is saved in the profile. Before sign-in the app follows the browser language and falls back to Hebrew. Hebrew runs right to left. What users type is shown as typed. A test fails when a text exists in only one language.
9. **Screen size.** Pages are designed for a phone first. On a computer, appointments and the car week use the extra width. The sketches are in `design/`. Loading and saving show a small driving car, see `design/README.md`.
10. **Places by name.** The place of an appointment is a name or an address, for example the name of a clinic. In turn 1 any text is accepted. In turn 2 the form suggests saved places: the two this person used last, up to three suggestions while typing, and a button that opens all saved places in a window over the form, with a search field and a scrolling list. The window opens in the centre of the screen, like every window in the app. The form therefore stays the same size however many places are saved. Choosing a place fills in its address, so the distance check does not depend on finding the clinic by name. A new place can be saved from the form. Everyone in the household sees the list and who marked a place as walking distance, but not who went there or when. Real places are saved only in the app, never in this repository.
11. **Signing in without email.** Some family members have no email address, so people sign in with a phone number and a password.
    - The number is an identifier only. It is not verified, because that needs paid SMS, so the app never treats it as proof of who someone is. Access to a household comes from the invitation.
    - The number is kept with the sign-in account and is not shown to other members.
    - The same number typed as `050...` or `+972 50...` is one account.
    - A failed sign-in never says whether the number exists.
    - National ID numbers were rejected because they are sensitive and are not secret.
    - "Remember me on this device" is on by default and keeps the person signed in. When it is off, the session ends with the browser. The app never stores the password. The form is marked so that the browser can offer to save it.
12. **Forgotten password.** Built in turn 3. Until then the project owner resets passwords in Supabase.
    - The member presses "I forgot my password" and enters their phone number. The answer is the same whether or not the number exists.
    - The person who created the household gets a notification. Nothing changes until they approve, because anyone who knows a phone number can send a request.
    - After approval they see a temporary password once and give it to the member. It works once, for 1 hour and at most 5 attempts, and only its hash is stored.
    - The member uses it to choose their own new password. The person who approved never learns the new password. The old password works until then, so a false request locks nobody out.
    - A member can have one open request at a time.
    - If the person who created the household forgets their own password, the project owner resets it in Supabase.
13. **Extending the time with the car, or returning it early.** Built in turn 3. A driver whose reservation is running can move its end later from the home page.
    - The overlap constraint applies, so it can run at most until the next `blocked` or `claimed` reservation. The app shows that limit.
    - A pending ride does not block the extension, as in decision 3, but the driver sees a warning before confirming.
    - Only the reservation changes. The time of the appointment stays as it was.
    - The other drivers are notified.
    - "I've returned the car" ends the running reservation now, so the car is free for others. The other drivers are notified, and so is every passenger with a pending ride during the freed time.
    - Only the driver who holds the reservation can extend or end it, and only while it is running.
14. **Settings.** Opens from the person's name. In turn 1: name, language, inviting the family and signing out. In turn 2: home address and "Our places".
    - "Our places" lists the saved places. Every member can add, correct or delete one. Each member marks walking distance only for themselves, and the list shows the names.
    - An appointment keeps its own copy of the place, so changing or deleting a place does not change existing appointments. `needs_car` is decided when an appointment is saved and is not recalculated.
    - Only the person who created the household can change the home address.
15. **Appointment from a message.** Built in turn 2.
    - The person copies a message on their phone and presses "Paste the message". The text appears in the form, and they check that it is the right one.
    - The clipboard is read only when the button is pressed. If the browser refuses, the person pastes into the field as usual.
    - Nothing goes to the LLM until they press "Fill in from text", and then only the text in the field.
    - "Correct the details" opens the normal appointment form, already filled in. The field also accepts text that the person types, not only a pasted message.
    - The LLM returns a missing detail as empty and never guesses it. A missing end time is set by the app to 30 minutes after the start and marked as an assumption. Any other missing detail has to be filled in before saving.
    - **Recording.** "Record the appointment" turns speech into text in the same field. The person checks the text, and then continues as with a pasted message.
      - The microphone is used only after the button is pressed, and stops at "Finish recording", at "Cancel", or after 60 seconds. "Cancel" sends nothing.
      - The recording goes through our server to Groq's speech-to-text, with the language of the interface. It is never written to our database or logs. The page says that it goes to an outside service.
      - If the browser refuses the microphone, or the service fails or its limit is reached, the page says so and suggests typing, or the microphone of the phone's keyboard. Text already in the field is kept, and new text is added after it.
    - **Relative dates.** The LLM returns words such as "tomorrow" or "Tuesday" as a relative date, and the app's own code works out the date in Israel time. A weekday means the next one to come. The result is marked as counted from today, because a copied message may be from an earlier day. If the weekday is today, or the date has already passed, the app asks.
    - **Unclear hours.** When the text does not say whether an hour such as "eight" is morning or evening, the app asks and never chooses. The appointment cannot be saved until it is answered. An hour written as 17:30, or with words such as "in the evening", is not a question.
    - The app does not read SMS by itself. Browsers do not allow it, and the inbox also holds bank codes and other private messages.
    - The app does not ask for the family's health fund. The person picks the message, so there is nothing to filter, and it is personal information the app does not need.
16. **Entering an appointment for someone else.** Built in turn 1, because it changes the tables and policies.
    - Only the person who created the household can do it, for any member. They see "Who is it for?" in the form and when adding from a message, and others do not. The database checks this too.
    - The appointment belongs to the member. They are notified, and can move or cancel it.
    - The car follows the owner's role. A driver's appointment reserves the car for that driver, and a passenger's appointment creates a pending ride.
    - The person who entered it sees its title, notes and place, and can move or cancel it. They do not see details of appointments the member entered.
17. **Conflict warning.** The form itself shows no warning while it is being filled in. Pressing save opens a window that says who has the car and when, with two choices: pick another time, or save without the car. The window also opens when the database refuses the reservation, since someone may have taken the car after the form was opened. Nothing is saved until the person chooses.
18. **Changing a password.** Built in turn 3. In settings, with the current password. Other devices are signed out.
19. **Family members.** The page for inviting the family also lists the members. Removing a member is built in turn 3.
    - Only the household's manager can remove someone, and not themselves.
    - Access ends at once. The removed person's appointments are deleted, their reservations are released, and rides they had claimed return to `pending`. The affected members are notified.
    - The removed person keeps their account and can join another household with a new invitation.
20. **Deleting an account.** Built in turn 3. In settings, with the current password.
    - The sign-in account, profile, appointments and their details are deleted for good. Reservations and rides are treated as in decision 19.
    - A manager first chooses another member to take over. If nobody else is in the household, the household is deleted too.
21. **Manager.** `households.manager_id` is the person who created the household, until they hand it over. Where this document says "the person who created the household", it means the current manager.
22. **Walking distance is personal.** Built in turn 2. In settings each member chooses how long they are happy to walk: up to 10 minutes (500 m), 20 (1 km), 25 (1.5 km, the default) or 35 (2 km). The rules use the owner of the appointment, also when the manager enters it for them. The first rule that fits applies:

    | The place | What happens |
    |---|---|
    | the owner marked it as walking distance | no car, without a question |
    | another member marked it, and the owner did not | the app asks whether it is walking distance for the owner too, however far it is |
    | within the owner's distance | the app asks whether the car is needed |
    | farther | the car is needed |
    | the address was not found | the app asks whether the car is needed |

    - After an answer that no car is needed, the app offers to remember the place as walking distance for the owner. "I need the car" counts for this appointment only.
    - The app shows minutes first and the distance in brackets, everywhere, because people judge time better than metres.
    - Distance is a straight line and the real walk is longer, so minutes = distance x 1.3 / 80 metres a minute, rounded up to 5. It is an estimate and is shown as "about". The rules compare metres, not minutes.
    - "I need the car" can always be changed by hand.
    - This refines the approved check 1. The approved text had one list for the family and one distance for everyone.
23. **How a notification appears.** Built in turn 1.
    - While the app is open, a new notification appears at once as a strip at the top of any page. It does not cover the form or stop what the person is doing. A ride request has "I'll take it" and "Later" in the strip.
    - Every notification about a ride that is still pending has "I'll take it", also when the appointment was moved or another driver gave the ride up.
    - A number beside "Notifications" shows how many are unread, until they are read.
    - When one driver claims a ride, the strip and the button change by themselves for the other driver: the ride is covered, and who is driving. The ride also shows as taken in the appointments and the car day.
    - If the other driver presses before the change arrives, the database refuses and the app says who already took the ride.
    - After the connection drops, or when the app is opened again, missed notifications and the current state are loaded. A notification is stored in the database first, so none is lost.
    - Nothing appears while the app is closed. That stays out of scope.
24. **Giving up a claimed ride.** Built in turn 1.
    - The driver who claimed a ride can press "I can't drive" until the ride's time ends, and confirms it.
    - In one transaction the ride goes from `claimed` to `pending`, `driver_id` is cleared and the car is free again. Only the driver who holds the ride can do this.
    - The passenger and the other drivers are notified at once, and the other drivers get a new request with "I'll take it".
    - The driver who gave it up can claim it again from the notifications.
25. **What the passenger sees.** When a driver claims the ride, the passenger gets a strip and a notification with the driver's name, and "waiting for a driver" on the appointment changes to the driver's name. While nobody has claimed it, the appointment keeps saying that it waits for a driver. The app never shows a ride as covered before the database has confirmed it.
26. **Dates.** Built in turn 1. Appointments are grouped by day, the nearest first. The heading is "Today", "Tomorrow", or the weekday with the date, such as "Thursday, 14 January". The year is added when it is not the current one. Notifications, ride requests and the car page follow the same rule. Days are counted in Israel time, and "Today" changes at midnight also while the app is open.
27. **The list of appointments.** Built in turn 1, except the row of days.
    - Only the list scrolls. The car's status stays above it, and "Add appointment" and the navigation stay at the bottom of the screen.
    - The heading of a day stays at the top of the list while its appointments scroll.
    - An appointment leaves the list when its end time passes, also while the app is open. One that is running stays. It is not deleted from the database, and the app has no page for past appointments.
    - **Row of days, built in turn 3.** Under the car's status, seven days starting today. A day with an appointment has a dot, and pressing it scrolls the list to that day. A day without one cannot be pressed. Screen readers get the full date and whether there are appointments. Later appointments are found by scrolling.
28. **Choosing a day on the car page.** Built in turn 1.
    - The page opens on today. A row at the top shows seven days starting today, with a dot on a day that has a reservation or a pending ride. Pressing a day shows its schedule.
    - "Other date" opens the phone's own date picker, for any other day.
    - The heading above the schedule names the day, as in decision 26. A day without reservations says that the car is free all day.
    - "Reserve the car" opens with the chosen day filled in. A past day can be viewed but not reserved.
    - Drivers and passengers can both look at any day. On a computer the page shows a whole week, and the arrows move between weeks.
    - The row of days on the appointments page, in turn 3, uses the same component.
29. **Choosing a time.** Built in turn 1. Pressing a time field opens a window with two wheels, hours and minutes, like setting an alarm clock.
    - It is drawn in the app and adds no library, because phones differ: the built-in picker is a wheel on some and a clock face on others.
    - Hours are 00 to 23. Minutes go in steps of 5. A time with other minutes that came from a message is kept and appears on the wheel.
    - Nothing changes until "OK". The arrow keys move the wheels on a computer.
    - Changing the start moves the end, so the length stays the same. An end that is not after the start cannot be saved, and the form says why.
    - "Pick another time" in the conflict window opens the wheel for the start.

## Risks to handle in turn 1

- Supabase Auth supports a phone number with a password, but normally confirms the number by SMS. Test first in turn 1 that it works with confirmation off and no SMS provider. If it does not, derive an internal address from the number, which is never shown and never receives mail.
- Password reset by another person is powerful. It runs on the server, checks that both people are in the same household, and tells the member that it happened. The person who approves could use the temporary password themselves, and that notification is what reveals it.

## Risks to handle in turn 2

- Pasted text is untrusted input. The model has no tools, its output is validated against a schema, and the user confirms the result before it is saved.
- Appointment text can hold medical details and goes to an outside LLM provider. The interface says so, and the form always works without it.
- Pasted text can be in Hebrew or English.
- API keys stay on the server and never reach the browser.
- An address may not be found. The app then asks the user whether the car is needed.
- Speech-to-text in Hebrew is not proven. Groq calls its Whisper models multilingual and does not mention Hebrew. Before building the button, test a few recordings of invented appointments, with dates, hours and street names. If the text is not good enough, the button is dropped and the page points to the keyboard's microphone.
- Groq's rate limits page, read on 1 January 2027, lists 10 requests a minute and 100 a day for speech-to-text. Check the real limits in the project's own account. They are shared by everyone who uses the app.
- Nominatim limits request rates, so results are cached and there is no search on every keystroke.

## Ideas, not planned

- A reminder to the drivers when a ride still has no driver the day before. Needs a scheduled job.
- "Send on WhatsApp" for a passenger with a pending ride. It opens WhatsApp with a ready message and a link to the app, and the person chooses whom to send it to. It uses no paid service and the app sends nothing by itself. It helps while the app has no notifications when closed.
- Sign-in with Google, for members who have an account.
- Installing the app from the browser (PWA). Considered in turn 3 only if time allows.
- Sharing a message straight from the phone's messages to the app. Works on Android only, after installing the app from the browser. Considered in turn 3 with the PWA.
- Android and iPhone stores, and notifications while the app is closed. After the course.
- Weekly digest, LLM-phrased notifications, conflict suggestions and schedule questions. Optional in the brief.
