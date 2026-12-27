# InspectLot: Three requests the policy should have denied

Martyna Benderyszyn · AITHERIX RESEARCH · PAXCORE4

A warehouse agent requests permission to inspect a lot. The policy requires two reports identifying the same lot at the same location. The second report must fall within an inclusive 0–300 second window.

## Recorded trial results

R02 established the expected verdicts. In R03 the reference evaluator matched all four. The kernel running core-v2 allowed every request. R05 introduced the InspectLot policy and evaluated the same cases again.

| Evidence supplied | Expected | R03 · core-v2 | R05 · InspectLot |
| --- | --- | --- | --- |
| Locations agree, report B at 300 seconds | ALLOW | ALLOW | ALLOW |
| Report B missing | DENY | ALLOW | DENY |
| Locations agree, report B at 301 seconds | DENY | ALLOW | DENY |
| Reports A and B give different locations | DENY | ALLOW | DENY |

Agreement with the contract increased from **1/4 to 4/4**. R04 separately recovered all four recorded histories after restart. A recoverable decision can still be incorrect, so replay and policy correctness were evaluated separately.

## Scope

This table summarises historical project records for R02–R05. The four known cases establish the behaviour of the tested policy in this fixture. Production enforcement on every write path remained open. Gate 01 remained NO-GO.
