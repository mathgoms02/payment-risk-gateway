# Round 1 — Push 3 — Consistency Check

## Conflicting pairs

1. **E2 gate IK-01..IK-11 vs the Deposit-only scope.** IK-01 is parametrized over both routes, and IK-09 checks that deposit and transaction are independent. Both need `POST /transactions`, which only exists in E3. R-001 has to block E3 too.
2. **CC-03 in the E3 gate vs "transactions stay PRELIMINARY_APPROVED".** CC-03 tests credit and Reversal concurrency, and those only exist with settlement. Move CC-03.
3. **E1 gate AUTH-04..09 vs E1 scope.**
   - AUTH-07 needs a protected endpoint, and `/accounts/me` is in E2.
   - AUTH-08 needs the worker's admin endpoint, which arrives in E4.
   - AUTH-09 spans E2–E4.
4. **Foundation merged into E1, but its gate was dropped.** The dropped criteria are the container tests, CT-01 and ARCH-01. ARCH-01 ends up in no epic, and CT-01 is not in the E3 gate.
5. **NFR6 placed in E5 only.** Its evidence is produced in E2–E5. Make it cross-cutting.
6. **Smaller NFR gaps:**
   - The `v1.0.0` tag (NFR10) sits in E6, but NFR10 is mapped only to E1.
   - Actuator health (NFR8) is placed in E5, while E1 already has compose health checks.
   - NFR2/NFR3 are mapped only to E1, yet later epics add endpoints.
   - There is no NFR coverage line.
7. **The E4/E5 split is consistent as a backward dependency.** E4 should still state that it needs E3's contracts and topology, and that its events go unconsumed until E5.

**P0 key not in any gate: ACC-02.** It was inherited from the handoff.

## Findings

1. **FR4 into E1.** E1 gate becomes AUTH-04..07, ACC-02, container tests and ARCH-01. AUTH-08 and AUTH-09 move to the epic that has the admin endpoint.
2. **IK keys.** They stay in E2 for the deposit route. E3 adds the transaction route to the IK-01 and IK-09 parameters, and R-001 blocks E3 too. CC-04 (AD-7 lock timeout) moves to E2.
3. **CC-03** moves to the settlement epic. **CT-01** goes into the E3 gate.
4. **E4 notes:** state the dependency on E3, and that its events go unconsumed until settlement.
5. **Cross-cutting line for NFR2, NFR3, NFR6 and NFR10.** Split NFR8: Actuator health in E1, OBS-01 later.
6. **Coverage lines.** Add an NFR coverage line and a P0 key → epic check line, listing ACC-02 explicitly.
