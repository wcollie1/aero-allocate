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
