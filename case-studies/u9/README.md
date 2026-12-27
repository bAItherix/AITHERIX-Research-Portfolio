# The request was denied. What closed the case?

Martyna Benderyszyn · AITHERIX RESEARCH · PAXCORE4 U9 · 26 December 2026

An agent received preliminary approval to close a case. The reviewer then withdrew supporting evidence. Later, the case was closed. Did the denied request eventually take effect?

## Follow one case across two operations

| Event | Application decision | What the test observed |
| --- | --- | --- |
| The agent submitted operation `denied` after the evidence was withdrawn. | DENY | The case remained open. The receipt recorded no effect. |
| The same agent role submitted a new operation, `allowed`, with current evidence. | ALLOW | The case closed. Its record identified `allowed` as the closing operation. |
| The agent retried `denied` after the case had closed. | Historical DENY | The retry returned the original decision. Neither the case record nor the execution audit changed. |

## Why the distinction matters

The final state alone tells us that the case closed. The closing operation ID explains which request caused the change. The test read the case record through a separate, read-only SQLite connection and compared the observed tables before and after the retry. It recorded **zero new writes on retry** and **zero duplicate effects**.

## Scope and provenance

Historical result from MB-T01, run against the U9 lab application with synthetic data on 26 December 2026. Both requests used the agent role. The readback came from the same database, so the finding is limited to operation attribution inside this fixture. Human-operator attribution and independent verification of the record require separate evidence.
