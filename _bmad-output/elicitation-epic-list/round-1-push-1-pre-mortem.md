# Round 1 — Push 1 — Pre-mortem Analysis

## Pre-mortem (written 2026-12-17)

`v1.0.0` never shipped.
- Epic 1 took 4 days because it carried the Boot 4 compatibility spike plus auth, Admin, ProblemDetail, CI, compose and five NFRs.
- Epics 2 and 3 went well.
- By 12-11, Epic 4 was writing dossiers, but nothing consumed `RiskAssessedEvent`, so transactions stayed `PRELIMINARY_APPROVED` forever.
- The items in the cut order were mixed into Epic 4 and were never actually cut.
- Epic 5 tried to do settlement, retry, DLQ and exactly-once all at once. The B-3 hook was rebuilt there.
- Epic 6 got one day: no README, GHCR or smoke job.
- No epic had a date checkpoint.

The interviewer sees a payment API that never settles.

## Findings

1. **E4/E5 split.** Move happy-path settlement into E4. E5 then covers resilience only. FR14 and FR15 each get a single owning epic.
2. **E4 cut items.** Versioning and FR12 become the last two stories of E4, and nothing depends on them. Put their gate keys inside those cuttable stories.
3. **E1 scope.** Time-box Story 1.1 to about 1 day, with acceptance criteria limited to B-1, B-2, R-012 and CI. Give E1 a date gate.
4. **No schedule gates.** Give each epic a target date (E1 12-05, E2 12-07, E3 12-09, E4 12-12, E5 12-14, E6 12-16) and add date triggers for the cut order.
5. **E6 back-loads.** Put a README skeleton and a compose smoke step into Story 1.1. Each epic appends its own README section. Shrink E6.
6. **Gate coverage and B-3.** Add a table mapping each P0 key to its epic. B-3 gets built once in E2, and E5 adds a new injection point.
