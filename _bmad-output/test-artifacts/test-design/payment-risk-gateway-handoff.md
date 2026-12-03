---
title: 'TEA Test Design → BMAD Handoff Document'
version: '1.0'
workflowType: 'testarch-test-design-handoff'
inputDocuments:
  - _bmad-output/test-artifacts/test-design-architecture.md
  - _bmad-output/test-artifacts/test-design-qa.md
sourceWorkflow: 'testarch-test-design'
generatedBy: 'TEA Master Test Architect'
generatedAt: '2026-12-03'
projectName: 'payment-risk-gateway'
---

# TEA → BMAD Integration Handoff

## Purpose

Bridges the system-level test design with `bmad-create-epics-and-stories`, so risks, blockers and critical scenarios become epic quality gates and story acceptance criteria. Scenario keys (`IK-01`, `CC-01`, …) are defined in the QA doc; reuse them verbatim in stories.

## TEA Artifacts Inventory

| Artifact | Path | BMAD Integration Point |
| --- | --- | --- |
| Test Design — Architecture | `_bmad-output/test-artifacts/test-design-architecture.md` | Blockers B-1..B-4, risk register, mitigation plans |
| Test Design — QA | `_bmad-output/test-artifacts/test-design-qa.md` | 85 scenarios P0–P3, story acceptance criteria |
| Risk Assessment | (embedded in architecture doc) | Epic risk classification, story priority |
| Coverage Strategy | (embedded in QA doc) | Story test requirements |
| Progress checkpoint | `_bmad-output/test-artifacts/test-design-progress-system.md` | Audit trail of the run |

## Epic-Level Integration Guidance

### Risk References

- **Gate blocker:** R-001 (idempotency, score 9) — the epic containing the Transaction story cannot close until IK-01..IK-11 are green.
- **High (score 6):** R-002 concurrency, R-003 outbox, R-004 exactly-once settlement, R-005 publisher confirms, R-006 access control, R-007 Smoke Test.
- **Walking skeleton first:** B-1 (`Clock`), B-2 (timing properties + 5 s confirm timeout) and R-012 (Boot 4 / Jackson 3 / Testcontainers 2) belong in the first story of the first epic.

### Quality Gates

| Epic (suggested) | Gate |
| --- | --- |
| Foundation (skeleton, contracts, CI) | One container test per dependency green in CI; CT-01 green; ARCH-01 rules in place |
| Identity & Access | AUTH-04..AUTH-09 green (R-006) |
| Accounts, Deposits & Idempotency | IK-01..IK-11 + ACC-03 + CC-02 green (R-001, R-002) |
| Payment Fast Path & Outbox | TX-01, TX-02, CC-01, CC-03, CC-04, OB-01..OB-04 green (R-002, R-003, R-005) |
| Risk Analysis, Dossier & Rule Configuration | RU-01, RU-05, AN-01..AN-03, RC-01, RC-03 green (R-004, R-008) |
| Settlement & Resilience | ST-01..ST-04, RS-01, RS-02 green (R-004, R-009) |
| Delivery (Smoke, load test, README) | E2E-01..E2E-05 green in CI; PERF-01 recorded (R-007, R-010) |

All epics: P0 = 100% pass, P1 ≥ 95%.

## Story-Level Integration Guidance

### P0/P1 Test Scenarios → Story Acceptance Criteria

| Story (suggested) | Must include as acceptance criteria |
| --- | --- |
| Walking skeleton | `Clock` bean; timing properties + `test` profile; container tests for PostgreSQL/Redis/MongoDB/RabbitMQ |
| Event contracts | CT-01, CT-02 |
| Register & login | AUTH-01..AUTH-07, AUTH-10 |
| Admin bootstrap & role checks | AUTH-08, AUTH-09 |
| View account & deposit | ACC-01..ACC-04 |
| Idempotency filter | IK-01..IK-11, AUTH-11; B-3 failure hook; B-4 raw-body hash documented in OpenAPI + README |
| Create Transaction | TX-01..TX-06, CC-01, CC-04 |
| Concurrency hardening | CC-02, CC-03, CC-05 |
| Outbox relay | OB-01..OB-07 |
| Risk Rules | RU-01..RU-06 |
| Risk Analysis & Dossier | AN-01..AN-05 |
| Settlement | ST-01..ST-06, ACC-05 |
| Rule Configuration | RC-01..RC-05 |
| Retry & DLQ | RS-01..RS-04 |
| Errors & OpenAPI | ERR-01, ERR-02 |
| Observability | OBS-01 |
| Smoke Test & compose | E2E-01..E2E-05 |
| Load test | PERF-01, PERF-02 |
| CI pipeline | SEC-01; Testcontainers job; compose + smoke job |

### Data-TestId Requirements

N/A — API-only product, no UI. Stable selectors are the ProblemDetail `code` values (e.g. `INSUFFICIENT_BALANCE`, `LOCK_TIMEOUT`); stories should name the code for every error they introduce.

## Risk-to-Story Mapping

| Risk ID | Category | P×I | Recommended Story/Epic | Test Level |
| --- | --- | --- | --- | --- |
| R-001 | DATA | 3×3=9 | Idempotency filter | API, INT |
| R-002 | DATA | 2×3=6 | Create Transaction; Deposit; Concurrency hardening | INT |
| R-003 | DATA | 2×3=6 | Outbox relay | INT |
| R-004 | DATA | 2×3=6 | Risk Analysis & Dossier; Settlement | INT |
| R-005 | TECH | 2×3=6 | Outbox relay; Risk Analysis & Dossier | INT |
| R-006 | SEC | 2×3=6 | Register & login; Admin bootstrap; every endpoint story | API |
| R-007 | OPS | 2×3=6 | Smoke Test & compose; CI pipeline | E2E |
| R-008 | BUS | 2×2=4 | Risk Rules | UNIT, INT |
| R-009 | OPS | 2×2=4 | Retry & DLQ | INT |
| R-010 | PERF | 2×2=4 | Load test | PERF |
| R-011 | TECH | 2×2=4 | Create Transaction | INT |
| R-012 | TECH | 2×2=4 | Walking skeleton | INT, UNIT |
| R-013 | OPS | 2×2=4 | CI pipeline | CI |
| R-016 | SEC | 1×3=3 | Register & login; CI pipeline | INT, API, CI |
| R-014 | DATA | 1×2=2 | Rule Configuration | INT |
| R-015 | DATA | 1×2=2 | Event contracts | UNIT |
| R-017 | OPS | 1×1=1 | Observability | INT |

## Recommended BMAD → TEA Workflow Sequence

1. **TEA Test Design** (`TD`) → this handoff (done)
2. **BMAD Create Epics & Stories** → consume this handoff; cite AD ids and scenario keys
3. **BMAD Sprint Planning**
4. **TEA ATDD** (`AT`, optional) → red acceptance tests for P0 scenarios per story
5. **BMAD Build → Code Review** per story, tests written with the code
6. **TEA Trace** (`TR`) / **NFR Assess** before `v1.0.0`

## Phase Transition Quality Gates

| From Phase | To Phase | Gate Criteria |
| --- | --- | --- |
| Test Design | Epic/Story Creation | All score ≥ 6 risks have a mitigation strategy (done); B-1..B-4 decided (2026-12-03) |
| Epic/Story Creation | Sprint Planning | Every P0 scenario key appears in exactly one story's acceptance criteria |
| Implementation | Story done | Story's P0 scenarios green in CI; P1 ≥ 95% |
| Test Automation | Release `v1.0.0` | Requirement coverage 100% of FR bullets; Smoke Test green on fresh clone; PERF-01 recorded |
