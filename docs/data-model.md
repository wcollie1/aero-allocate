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
- **Flight** represents one scheduled departure. Each flight has its own ID, flight number, scheduled departure time, assigned aircraft ID and expected passenger count.
- **Maintenance request** references the installation needing replacement and the affected flight. For the first simulation, assume one affected departure per request. Store both delay estimates on the request.
- **Decision** preserves the recommendation, input snapshot, final choice, actors, time and justification.
- **Reservation** links a decision and a request to one spare unit. A unit may have many past reservations and at most one active reservation.

## Exercise

S-43 arrives with the same part number as S-42. Which fields can the two units share? Which field or combination of fields could a database use to prevent registering S-42 twice?

Next, sketch the rows that change when S-42 is staged for A. Explain why the removal date for S-17 should still be empty.

## Design walkthrough · What does one row mean?

The following examples are fictional. The columns are a proposal for discussion before writing SQL.

### Aircraft · one physical airframe

| aircraft_id (primary key) | tail_number | model | seat_capacity | operational_status |
| --- | --- | --- | ---: | --- |
| 1 | SIM-A | A320 | 180 | Maintenance hold |
| 2 | SIM-B | A320 | 162 | Available |

Use a stable internal ID and keep current tail numbers unique. Seat capacity describes the current cabin configuration. A model can have several configurations. The simulation takes operational status from a human input and makes no determination of airworthiness. A status change updates the current view. Add a status history only if we need to reconstruct past states.

Range does not affect this allocation rule. If a later feature needs a reference range shared by a model variant, store it once per variant with its units and assumptions.

### Flight · one scheduled departure

| flight_id (primary key) | flight_number | scheduled_departure (UTC) | aircraft_id | expected_passengers |
| --- | --- | --- | ---: | ---: |
| 101 | AX42 | 2026-01-15 09:00 | 1 | 100 |
| 102 | AX42 | 2026-01-16 09:00 | 1 | 150 |

The schedule can repeat a flight number. The primary key distinguishes the departures. Both rows point to the same aircraft through a foreign key. This is a one-to-many relationship.

The earlier sketch put passenger count on the request. Linking the departure avoids maintaining conflicting counts across multiple requests. Preserve the count actually used in the decision snapshot so later booking changes cannot alter the audit trail. If the assigned aircraft changes, recheck the request and recompute the recommendation before approval.

### Installation · one uninterrupted period on one aircraft

This separate example follows a single unit through removal and refitting. Dates are simplified for readability.

| installation_id (primary key) | unit_id | aircraft_id | installed_at | removed_at |
| --- | --- | ---: | --- | --- |
| 501 | 17 | 1 | 2025-01-01 | 2025-08-01 |
| 502 | 17 | 2 | 2025-09-01 | NULL |

Unit 17 is serial S-17. Close the first installation by recording removal. Insert a second row when refitting the same unit. NULL here means the installation is still open. Disallow overlapping periods for a unit and require removal to follow installation.

The first installation is the earliest recorded start for unit 17. The current installation started in September. Use that current start for the time-installed tie-break. The gap between installations counts toward neither period. Wear is a separate measurement.
