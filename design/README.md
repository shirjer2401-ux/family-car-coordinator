# Design

Open `sketches.html` in a browser. It shows the main pages in Hebrew and English, with invented people. The switch at the top changes the language. The sketches show layout and wording. They are not application code.

## Idea

The first question in this family is always "is the car free?", so the home page answers it before anything else. The status looks like a licence plate: yellow when the car is taken, white and green when it is free.

## Pages

| Page | Who | Turn |
|---|---|---|
| Sign in with a phone number | everyone | 1 |
| Join from an invitation link | everyone | 1 |
| Set up a household and add family members | the person who creates it | 1 |
| Home page before the first appointment | everyone | 1 |
| Appointments (home) | everyone | 1, the row of days in 3 |
| Add or move an appointment, with the conflict warning | everyone | 1 |
| Saved places in the appointment form | everyone | 2 |
| Settings | everyone; only the household's creator can invite | 1 |
| Our places | everyone | 2 |
| A ride request as a strip, for both drivers, and giving it up | drivers | 1 |
| The same ride, as the passenger sees it | passenger | 1 |
| Loading, with the driving car. Saving is shown in the appointment form | everyone | 1 |
| Car, one day at a time, with a choice of day | everyone; only drivers can reserve | 1 |
| Notifications, with "I'll take it" | everyone; only drivers can claim | 1 |
| My rides | passenger | 1 |
| The car is with you: extend or return | drivers | 3 |
| Add from text, and the "close to home" question | everyone | 2 |

Navigation: Appointments, Car, Notifications. Settings, with the language, opens from the header.

## Who fills in what when a family joins

| Sketch | Who | What they do |
|---|---|---|
| 3. Set up a household | only the person who creates it | names the household, gives their own name and role |
| 4. Add family members | only the person who created it | adds each person with a name and a role, and sends them a link |
| 2. Join from a link | each invited person | confirms the name, enters a phone number and chooses a password |

An invited person never chooses their own role. The text above each sketch is a note for us and is not part of the app.

## On a computer

It is one app that rearranges itself. From 1000 px wide:

- Navigation moves from the bottom to the side, and settings open from its foot.
- Appointments shows the car status and notifications beside the list.
- Car shows a whole week, starting on Sunday, instead of one day.
- Forms keep their phone width and sit in the centre.
- Notifications stays a single list in the centre, with each button beside its text.

## Colours

| Name | Value | Use |
|---|---|---|
| Ink | `#14323b` | text, main buttons |
| Paper | `#f2f5f4` | page background |
| Plate | `#f7c52d` | times when the car is taken |
| Free | `#1d7a5f` | the car is free, a ride is covered |
| Waiting | `#b4481e` | a ride without a driver, a conflict |

A state is never shown by colour alone. It always has words too.

## The driving car

The owner's wish: waiting looks like a car on its way. A small yellow car drives while the app opens, while a page loads and while something is saved.

- It is the only waiting animation in the app. There are no spinners.
- It appears only when waiting takes longer than 0.3 seconds, and the app never waits longer just to show it.
- While saving, it takes the place of the button, so nobody saves twice.
- It drives in the reading direction: to the left in Hebrew, to the right in English.
- There is always text beside it, such as "Saving…", and screen readers get that text.
- When a phone is set to reduce motion, the car stands still.
- It is drawn in the code as SVG, with no image file and no added library.

## Rules

- On the appointments page only the list scrolls. The car's status, "Add appointment" and the navigation stay in place, and the current day's heading stays at the top of the list.
- Long forms show only what is almost always needed. In the appointment form, recent places open from the place field, and the car's travel and return times sit behind one summary line with "Change".
- Windows open in the centre of the screen, on a phone and on a computer. They close with a button, Escape or a press outside.
- Phone first, 360 px wide and up, with three pages widened for a computer. Touch targets are at least 44 px high.
- Layout uses logical CSS properties (`inline-start`, not `left`), so Hebrew and English share one stylesheet.
- Times stay left to right in both languages.
- Hebrew wording avoids gendered forms: "ההסעה עליי" and not "אני לוקח/ת". The app does not know anyone's gender, so sentences about a named person must be neutral too: "בקשת הסעה: מרים" and not "מרים צריכה הסעה". Some sketches still break this rule, and the translation files must not.
- Who is driving is written "ההסעה על דנה", and "ההסעה עליך" for the driver. It matches the button "ההסעה עליי".
- Font: Heebo, with system fonts as a fallback.
- Another member's appointment shows the owner and time only, never the title.
- "Who is it for?" appears only for the person who created the household.
