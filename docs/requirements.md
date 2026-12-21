# Requirements for the first simulation

One airport, one compatible replacement unit per request and one allocation decision at a time per unit. Multiple operators may act concurrently.

## Ranking

1. Consider only open, eligible requests for the available part type. With no available unit or no eligible request, explain why no allocation can be made.
2. Multiply passenger count by estimated minutes prevented. Minutes prevented are the expected delay without the unit minus the expected delay with it. Exclude requests with no positive benefit from automatic ranking.
3. For equal top scores, compare simulated wear of the installed components on a common scale. Prefer significantly higher wear. For equal wear, prefer the earliest installation. Explain each comparison.
4. Proposed fallback — send missing or incomparable wear readings, missing dates needed for a tie, and unresolved ties to the mechanic. Record the reason for the choice. The threshold for significant wear and treatment of small differences remain open.

## Operator and mechanic actions

- A recommendation leaves inventory unchanged. Rejection alone records a reason and leaves the unit available.
- An operator can approve and stage a unit. The mechanic has final authority and may override the choice with a recorded reason before installation. A change after staging must resolve the existing reservation before reassignment. Recheck eligibility and availability at approval.
- Save the original recommendation, scores, selected request, part number, serial number, actor, time and reason where applicable. Preserve the original decision when recording subsequent events.
- Approval stages the specific unit for one request. Only the assigned unit and request can be signed off together. Record mechanic identity and installation time. Repeated sign-off must never consume another unit.

| Event for P-101, serial S-42 | State | Available | Staged | On hand |
| --- | --- | ---: | ---: | ---: |
| Recommendation generated | Available | 1 | 0 | 1 |
| Operator approves | Staged | 0 | 1 | 1 |
| Mechanic signs off | Installed | 0 | 0 | 0 |

On hand counts available and staged units in this simulation. Installed units remain in the history.

## Acceptance scenarios to turn into tests

| Scenario | Expected outcome |
| --- | --- |
| A saves 40 × 90 and B saves 150 × 60 | B wins regardless of component age. |
| A saves 100 × 60 and B saves 50 × 120. Wear is equal. A was fitted in 2024 and B in 2022. | Both save 6,000. B wins on time installed. |
| Same score tie, A has significantly more wear and was fitted later | A wins on wear. |
| Same equal-wear tie, but B has no installation date | Under the proposed fallback, the mechanic resolves the tie. |
| Mechanic chooses A over B without a reason | Refuse the override and leave stock unchanged. |
| Two operators approve S-42 for different requests simultaneously | Exactly one succeeds. The other sees a conflict and refreshed availability. No approval is logged as successful for the losing request. |
| Mechanic signs off twice for S-42 | Only one installation is recorded. |

## Open questions

How should the simulation classify a small nonzero wear gap? Should dispatch approval alone allow staging before mechanic review?

If work is canceled after staging, who confirms the unit is back in stock before it can be allocated again?
