# Lessons learned

Each entry starts with a scenario that challenged a design choice. The checks below describe future tests.

## 01 · Equal scores can hide different situations

100 passengers saving 60 minutes and 50 saving 120 minutes both yield 6,000 passenger-minutes. A score alone cannot choose between them.

**Concept — tie-breaking.** Compare wear on the installed components next. A newer part may have seen heavier use. When wear is equal, prefer the earlier installation. Change only wear in a test and verify that it can reverse a tied recommendation but cannot overturn a higher passenger benefit.

## 02 · A missing measurement is different from zero

If A has a wear reading and B has none, substituting zero invents evidence in favor of A.

**Concept — missing data.** Preserve the unknown value and request human review. Test with a real zero and a missing reading separately.

## 03 · A recommendation and a decision are different records

A mechanic may know that an aircraft will remain delayed for unrelated work. If the software overwrites the recommendation with the final choice, reviewers lose the context for the override.

**Concept — audit trail.** Retain the inputs, recommendation, selected aircraft, decision maker, time and reason. Verify that a later change to a wear reading cannot rewrite an earlier explanation.

## 04 · A canceled job can leave a spare in a toolbox

An operator cancels an approved job after the mechanic collects the spare. Showing the unit as available immediately could send someone to an empty shelf.

**Concept — state machine.** A transition needs a condition. Proposed rule: keep the serial staged until its return is confirmed. Check availability both before and after confirmation.

## 05 · Two correct screens can produce a double booking

Two operators see one available unit before either approves. Disabling a button on one screen leaves the other screen untouched.

**Concept — race condition.** The invariant is one active reservation per unit at most. Have the database check availability and claim the unit in one operation. Test two simultaneous attempts and expect one success, one conflict and one active reservation.

## 06 · Make an ambiguous rule testable

“Significantly more wear” needs a measurement scale, a threshold and a boundary rule. With a hypothetical five-point threshold, 80 versus 84, 85 and 86 test below, exactly at and above the boundary.

**Concept — acceptance criteria.** Agree on expected outcomes for those three examples before implementing the rule. Five points is an illustration for this simulation.

## 07 · How Git records a folder

When publishing the first design notes, we needed to verify that the local files and the GitHub copy matched. Both root trees had the same ID, beginning with `8568799`.

**Concept — Git objects.** A blob stores file contents. A tree lists names, modes and object IDs for one directory. A commit points to the root tree and records the author, message and parent history.

Run `git ls-tree f08bea0` to see the README blob and the docs tree in that snapshot. Run `git ls-tree -r f08bea0` to list the files inside the folders too. Editing this journal changes its blob, the docs tree and the root tree. The unchanged README keeps its blob ID.

Markdown files are plain text. Git stores the text and GitHub renders the headings, links and tables for readers.

## 08 · Decide what one row represents

An aircraft has 180 seats. Today's AX42 expects 100 passengers and tomorrow's expects 150. Updating a passenger count on the aircraft would erase the distinction between those departures.

**Concept — normalization.** Store each fact with the thing it describes. Capacity belongs to the current aircraft configuration. Expected passengers belong to one flight. Check that changing tomorrow's count leaves today's flight and earlier decisions unchanged.

## 09 · A relationship can have its own history

A component leaves aircraft A, spends a month off-wing and then joins aircraft B. A single installation date on the unit cannot answer both “When was it first fitted?” and “When did it join B?”

**Concept — relationship history.** Each installation row records one period linking a unit and an aircraft. Test that a second installation is rejected while the first is open, then succeeds after removal. Both periods must remain queryable.

See the [worked examples](data-model.md).

## 10 · Validate input and enforce the rule at the database

Two operators check the same new tail number. Both see it is free. They submit a moment apart. A pre-check can help users, but only one insert should succeed.

**Concept — data integrity.** The form gives immediate feedback, the API normalizes and validates incoming values, and constraints protect every database write, including imports.

| Input or event | Application behavior | PostgreSQL safeguard |
| --- | --- | --- |
| Negative seat count | Explain that seats cannot be negative | `NOT NULL CHECK (seat_capacity >= 0)` |
| Mixed-case status with surrounding spaces | Trim and uppercase, then validate against known codes | Require a non-null status from a fixed list using `CHECK` |
| Two submissions of the same tail number | Normalize case and spaces, then handle a duplicate as a conflict | Require canonical nonempty values and enforce `UNIQUE NOT NULL` |

“Ready to fly” requires an explicit mapping if accepted. Changing case alone cannot translate it to AVAILABLE. A dropdown can display friendly wording while submitting a stable code.

**Checks to implement.** Try a direct insert with negative seats. Then submit the same canonical tail number from two sessions. Expect one saved aircraft and one clear conflict. Decide separately whether a zero-seat configuration belongs in scope.

**Why PostgreSQL fits.** Foreign keys connect flights, aircraft and installations. Transactions let reservation and audit writes succeed or fail together. These specific requirements guide the database choice more than the visual shape of the data.

## 11 · Name the check by the question it answers

A signed-in operator submits a capacity of −50. Authentication establishes identity. Authorization determines whether this operator may edit the aircraft. Validation asks whether −50 is a permitted seat count. Even a fully authorized operator can submit invalid data.

**Layered validation.** The form gives feedback. The API normalizes and validates the request. PostgreSQL checks constraints during the write. Error handling translates a rejected write into a useful response. Multi-factor authentication concerns identity.

**SQL vocabulary.** A row represents an aircraft. The tail number is a column. A CREATE TABLE statement defines one table in the database design. A canonical value such as AVAILABLE is the agreed representation of a status.

See [why we chose PostgreSQL](decisions/002-postgresql.md).

## 12 · What survives a container replacement?

Suppose we add aircraft N482AA after setup. Restarting the same container keeps its writable files. Removing the container deletes that writable layer. Where PostgreSQL wrote its files determines whether the record survives.

**Named volume.** Our plan is to have Docker manage a storage area called `postgres_data` and mount it at PostgreSQL's data directory. A mount makes that storage accessible at a folder inside the container. PostgreSQL writes its live database files there. When we replace the container, we can attach the same volume to a compatible PostgreSQL instance.

The volume stays on the Docker host. Cloning the repository on another computer brings over the setup instructions and any committed seed data. It does not copy local database changes. Losing the volume or deleting a row can still lose data, so recovery requires a separate backup.

**Future experiment.** Insert an aircraft absent from the seed data, recreate the database container with the same image and named volume, then query the aircraft again. Expect the record to remain. This tests persistence separately from a version upgrade or backup restoration.
