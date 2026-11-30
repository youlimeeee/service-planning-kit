# Example: reschedule a reservation

This example shows how the templates connect. It is illustrative and does not describe a real service policy.

## Goal

Let a signed-in customer request a different reservation time.

## Confirmed facts

- A reservation has an owner, a scheduled time, and a status.
- The customer must be able to see whether the requested change succeeded.

## Open questions

- How close to the reservation time can a customer request a change?
- Does changing the time require provider approval?
- What happens if the selected time is taken before confirmation?

## Main flow

1. Customer opens a confirmed reservation.
2. Customer chooses a new available time.
3. System checks availability again before saving.
4. System shows either the confirmed new time or a clear reason the change could not be completed.

## Policy rules

| Condition | Behavior |
| --- | --- |
| New time remains available | Save the new time and show confirmation |
| New time is no longer available | Keep the original reservation and ask the customer to choose again |
| Customer is not signed in as the reservation owner | Do not reveal or change the reservation |
| Save request times out | Show that the result is unknown and provide a safe way to check status before retrying |

## QA scenarios

| ID | Scenario | Expected result |
| --- | --- | --- |
| QA-01 | Owner selects an available time | New time is saved and displayed |
| QA-02 | Availability changes before save | Original time remains; customer can select again |
| QA-03 | Another account opens the reservation link | Reservation details are not exposed |
| QA-04 | Save request times out | Customer is not told the change definitely failed or succeeded; status can be checked |
