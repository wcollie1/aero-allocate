# 001 · Ranking and reserving a scarce part

**Status** · Proposed for the first simulation

## Why this score?

Earliest departure favors urgency and passenger count favors larger flights. Passenger-minutes saved combines the number affected and the delay that allocating this unit can actually prevent. It leaves out missed connections, downstream flights and other costs. The result is specific to this objective.

## Why compare wear before installation dates?

The initial design favored the earliest installation on a score tie. A newer component may see heavier use. Prefer significantly greater simulated wear when readings are comparable and use time installed for equal wear. Compare the components being removed, never the spare on the shelf.

This decision requires data that dates alone cannot supply. A simulation percentage is a fictional input, not a maintenance limit. A threshold and a policy for close readings still need agreement. Missing evidence should trigger review.

## Why allow overrides?

The mechanic has final authority over the allocation. Operators and mechanics may know about a disruption outside the model. Store both the recommendation and the actual choice with the reason so a reviewer can reconstruct the decision. An override must still respect eligibility and availability.

## Why stage a serial number?

Reserving at recommendation time would block stock while people explore options. Waiting until installation would let two people promise the same unit. Staging at approval prevents both problems but requires a release process for canceled work.

A part number identifies the type. The combination of part number and serial number identifies the physical unit in this simulation. Store one current state per unit and derive counts from those states.

The planned database operation changes the unit from available to staged only if it is still available. Save the assignment and audit event in the same transaction. If no row changes, report a conflict. If recording the decision fails, roll back the reservation. This keeps concurrent approvals safe even when both screens show the same old count.
