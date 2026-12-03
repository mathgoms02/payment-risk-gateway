# Round 1 — Push 2 — Steelmanning

## Opposing case

Close the loop first with a thin vertical slice, then harden it.

- The riskiest part, the two-way messaging plus settlement, is first exercised in E5, right before release.
- The items in the PRD cut order (versioning, FR12) sit in E4, which comes before E5, and E5 cannot be cut.
- E3 and E4 each end with transactions stuck in `PRELIMINARY_APPROVED`, so neither delivers visible value.
- A repo with the loop closed and no rule tuning is credible to an interviewer. A repo with tuning and no settlement is not.

## What survives

The full reorder does not hold up. E2 before E3 is correct, and E3 already removes the outbox and broker risk.

What does hold up:
- The boundary between E4 and E5 is in the wrong place. Verdict and settlement go together. Tuning and failure handling are separable, and tuning is the cuttable part.
- Some cross-cutting work starts too late: NFR8, and the first compose run.

## Findings

1. **Re-split E4 and E5 into three epics:**
   - E4 "settled verdict": FR11, FR13, FR14, FR15, FR9 end to end, with a fixed default config.
   - E5 "failures": FR18, DLQ, replay, B-3.
   - E6 "Admin tunes": FR16, FR17, FR12, versioning, AD-11. Within this epic, the cuttable stories go last.
   - The interviewer epic becomes E7.
2. **IK keys and the Transaction endpoint.** Split the IK keys by endpoint, with the transaction-replay keys in E3. Alternatively, state that the IK keys are endpoint-agnostic.
3. **NFR8 too late.** Add MDC and correlation-ID propagation early (Story 1.1 or the first E3 story). Keep only the cross-service verification test in settlement.
4. **E2E all in the last epic.** Move the happy-path E2E key into the epic that closes the loop.
5. **Story 1.1 overloaded.**
   - Keep modules, R-012, compose and CI, with one container test.
   - Move B-1, B-2 and ProblemDetail to Story 1.2.
   - Add the Mongo and Rabbit container tests when they are first used.
   - Check whether AUTH-01..03 are P0.
