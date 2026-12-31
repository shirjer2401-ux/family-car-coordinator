# Framing: Family Appointments & Car Coordinator

The lecturer approved the proposal behind this document. The specification in `docs/SPEC.md` changes on every turn of the spiral. This document changes only when the problem itself changes.

## Problem statement

A family's appointments (doctors, hairdresser, cosmetician) are scattered across apps and messages. The family shares one car, so its members also have to agree who takes it and when. A family member who does not drive needs a ride to any appointment that is too far to walk to.

## Who it is for

One household that shares one car.

- **Driver:** manages their own appointments, reserves the car with or without an appointment, and claims rides.
- **Passenger:** does not drive. Manages their own appointments, and asks for a ride when an appointment needs the car.

## Definition of done

Each item is done when its checks pass.

### 1. Appointments and the automatic car check
- A signed-in user can add an appointment by form, or from free text that an LLM turns into validated JSON.
- A location that the person saved as walking distance gives `needs_car = false`. If only another member saved it, the app asks.
- Any other location within the person's walking distance, 1.5 km from home unless they changed it, makes the app ask whether the car is needed. After "No", the app offers to save the place as walking distance for them.
- A location farther than that gives `needs_car = true`.

### 2. Car reservations and conflicts
- The car cannot be reserved for a time that overlaps an existing reservation, and the user sees a conflict warning.
- When a driver reserves the car, the other driver gets an in-app notification in real time.

### 3. Ride coordination
- A passenger's appointment that needs the car creates a `pending` ride, and every driver is notified.
- "I'll take it" moves the ride from `pending` to `claimed` atomically. When two drivers claim at the same moment, exactly one succeeds.
- After a claim, the passenger learns who is driving and the other driver learns that the ride is covered.

### 4. Permissions
- A user cannot read or change another household's data.
- The database itself refuses a passenger who tries to claim a ride or reserve the car, even when the request bypasses the interface.

### 5. Moving and cancelling
- Cancelling an appointment releases its reservation or ride and notifies the other family members in real time.
- Moving an appointment checks the new time for conflicts, updates its reservation or claimed ride, and notifies the other family members in real time.

## Out of scope

- Integration with clinics, health funds or salons.
- SMS, WhatsApp, email and web push notifications.
- Schedule optimization. Walkability, distance, conflicts and claims follow deterministic rules.
- More than one car in a household.
- Paid services. Everything runs on free tiers.
