# aero-allocate

AeroAllocate is a simulation for answering a dispatcher's question. If two aircraft need the last compatible spare, which allocation would prevent the most passenger delay?

**Design stage.** The examples use fictional data. The application and automated tests are still to come.

## Try a decision

| Aircraft | Passengers | Delay prevented | Passenger-minutes saved |
| --- | ---: | ---: | ---: |
| A | 100 | 60 min | 6,000 |
| B | 50 | 120 min | 6,000 |

The score ties. If A's installed component has substantially more wear, the system recommends A. If wear is equal, the component installed earlier takes priority. The mechanic has final say and records the reason for an override.

Approving the allocation reserves one specific spare. Mechanic sign-off records installation. The simulation assumes eligibility has already been determined and makes no airworthiness decisions.

## Lessons learned

[Read the engineering journal](docs/lessons-learned.md) for the edge cases that shaped the design, including a canceled repair and two operators racing for the same unit.

## Project documentation

- [Requirements and acceptance scenarios](docs/requirements.md)
- [Decision record 001 · Allocation and inventory](docs/decisions/001-allocation.md)
- [First data model · Follow a single spare](docs/data-model.md)
