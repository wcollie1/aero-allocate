# First data model

Start with one question. Which unit is worn, and which unit are we promising to the mechanic?

| Part number | Serial | State | Aircraft | Installed on | Simulated wear |
| --- | --- | --- | --- | --- | --- |
| P-101 | S-17 | Installed | A | 2025-01-01 | 90% |
| P-101 | S-23 | Installed | B | 2022-01-01 | 40% |
| P-101 | S-42 | Available | — | — | Unknown |

The requests for A and B each save 6,000 passenger-minutes. A has the newer but more worn component. If the wear gap qualifies, A gets the recommendation. Approval reserves S-42. The two existing installations stay unchanged until the actual replacement.

## Sketch the relationships

- **Aircraft** has an aircraft ID as its primary key, a value that uniquely identifies one row.
- **Part unit** has a unit ID as its primary key. The pair (part number, serial number) must also be unique. Several units can have the same part number.
- **Installation** links a unit to an aircraft through foreign keys, values that point to rows in other tables. Record when it was fitted and removed. Keep previous installations for history.
- **Maintenance request** references the installation needing replacement and records passenger count and both delay estimates.
- **Decision** preserves the recommendation, input snapshot, final choice, actors, time and justification.
- **Reservation** links a decision and a request to one spare unit. A unit may have many past reservations and at most one active reservation.

## Exercise

S-43 arrives with the same part number as S-42. Which fields can the two units share? Which field or combination of fields could a database use to prevent registering S-42 twice?

Next, sketch the rows that change when S-42 is staged for A. Explain why the removal date for S-17 should still be empty.
