# Specification

Status: **draft for turn 1**. Items marked PROPOSED need the project owner's decision before code depends on them.

## Turns of the spiral

| Turn | Scope | Status |
|---|---|---|
| 1 | Sign-in, household, manual appointments, car reservations, conflicts, atomic claim, move and cancel, notifications, first deployment | not started |
| 2 | Walkable places, distance check, free-text extraction | not started |
| 3 | Race tests on the deployed app, edge cases, interface polish, merge readiness | not started |

Each turn ends with an entry in `docs/SPIRAL.md`: what was specified, what the checks showed, and what changed in this file as a result.

## Data model

- `households`: id, name, home_lat, home_lng
- `profiles`: id, household_id, full_name, role (`driver`, `passenger`)
- `walkable_places`: id, household_id, name, address, lat, lng
- `appointments`: id, household_id, owner_id, title, location, lat, lng, start_time, end_time, needs_car, status (`scheduled`, `cancelled`), notes
- `car_reservations`: id, household_id, appointment_id (nullable), driver_id (null while pending), status (`pending`, `claimed`, `blocked`, `cancelled`), start_time, end_time
- `notifications`: id, household_id, recipient_id, reservation_id, message, is_read, created_at

## Rules the database enforces

- Row Level Security is on for every table.
- Overlaps are refused by a constraint, not by a check in the interface.
- A claim is one conditional update that succeeds only while the ride is `pending`.
- An appointment, its reservation and its notifications change in one transaction.
- Users cannot change their own `role` or `household_id`.

## Decisions needed

1. **Joining a household.** The approved brief does not say how members join or who sets roles. PROPOSED: the first user creates the household and gets an invite code for each role. A user never picks their own role freely, because that would bypass the passenger restrictions.
2. **Meaning of `blocked`.** PROPOSED: `blocked` is a driver's own use of the car, and `claimed` is a passenger's ride that a driver took.
3. **Pending rides and conflicts.** PROPOSED: a pending ride does not hold the car. Conflicts are checked when a driver claims it. If the car is taken by then, the claim is refused with a reason.
4. **Length of a reservation.** PROPOSED: the car is taken from the start to the end of the appointment, plus an editable travel margin of 30 minutes on each side.
5. **Moving a claimed ride.** PROPOSED: the ride returns to `pending` and the drivers are asked again, because the driver agreed to the old time. A move of a driver's own appointment into a taken slot is refused.
6. **Privacy inside the household.** PROPOSED: other members see the time, the owner and whether the car is taken. Only the owner sees the title and notes of an appointment, since these can be medical. A driver who is asked for a ride also sees its location.

## Risks to handle in turn 2

- Pasted text is untrusted input. The model has no tools, its output is validated against a schema, and the user confirms the result before it is saved.
- Appointment text can hold medical details and goes to an outside LLM provider. The interface says so, and the form always works without it.
- API keys stay on the server and never reach the browser.
- An address may not be found. The app then asks the user whether the car is needed.
- Nominatim limits request rates, so results are cached and there is no search on every keystroke.
