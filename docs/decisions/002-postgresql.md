# 002 · Use PostgreSQL for the first implementation

**Status** · Selected for the design. Setup and testing are pending.

## Decision

Use PostgreSQL to store aircraft, departures, installation history, reservations and decision records.

## Why this fits the workflow

A mechanic needs to trace one serial number across several aircraft. Foreign keys tie installation records to units and aircraft. A reservation must claim a spare and record the decision together. A transaction makes those changes succeed or fail together. A conditional update that only claims an available unit prevents two simultaneous approvals from both succeeding when the application checks the affected row count.

## Alternatives and costs

- **SQLite** simplifies local setup and supports relational constraints. It allows one writer at a time. PostgreSQL lets us practice concurrent writes against the same database engine we plan to deploy.
- **A document database** could keep an entire decision snapshot together. Tracking a moving component across aircraft would still require a strategy for references, history and concurrent updates. Document databases differ in how they support transactions.
- **PostgreSQL** requires running a server and managing schema changes. We accept that setup cost for the relationships and concurrency controls above. If decision inputs vary later, a JSONB column can hold the varying fields while identifiers and constrained values stay in regular columns.

## How to test the decision

Try to save an installation for an unknown aircraft. Race two approvals for one serial. Simulate a failed audit write. Expect a rejected reference, one successful reservation in the race and no stranded staged unit after rollback.
