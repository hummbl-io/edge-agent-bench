# Decision Log

## D-001 — Independent project

**Date:** 2026-07-10  
**Decision:** Edge Agent Bench is an independent HUMMBL project, not a PeptideCheck workstream.  
**Implication:** Separate repository, ownership, management, sources, contributors, data, hardware inventory, and commercial thesis.

## D-002 — Private clean-room repository

**Date:** 2026-07-10  
**Decision:** Repository remains private during research and engineering.  
**Implication:** Public release requires a separate promotability, source, license, security, and legal review.

## D-003 — Blank origin

**Date:** 2026-07-10  
**Decision:** Start from an empty repository with no imported history.  
**Evidence:** GitHub connector verified repository size `0` before initial commit.  
**Implication:** No fork, mirror, or copy from PeptideCheck or another private product repository.

## D-004 — Workload before hardware

**Date:** 2026-07-10  
**Decision:** Define workloads, controls, metrics, and falsification gates before selecting or purchasing hardware.  
**Implication:** Existing hardware is the mandatory first control.

## D-005 — Pi is a candidate, not the architecture

**Date:** 2026-07-10  
**Decision:** Pi CLI is the first runtime candidate. The repository remains vendor- and runtime-neutral.  
**Implication:** Other CLIs, lightweight runners, and custom runtimes may be compared using the same fixtures.

## D-006 — Naming symmetry has zero technical weight

**Date:** 2026-07-10  
**Decision:** “Pi on Orange Pi” may motivate an experiment but receives no scoring advantage.  
**Implication:** Recommendations are based on correctness, security, privacy, reliability, power, lifecycle, cost, and operator burden.

## D-007 — Negative results are successful outputs

**Date:** 2026-07-10  
**Decision:** `do not purchase`, `defer`, `unsupported`, and `existing hardware wins` are valid successful findings.  
**Implication:** No issue is judged by whether it promotes a board or runtime.

## D-008 — Initial issue order

**Date:** 2026-07-10  
**Decision:** Execute issues in this order:

1. #2 clean-room foundation;
2. #3 governance and security plus #4 experiment charter;
3. #5 public/synthetic workload suite;
4. existing-hardware baseline, runtime compatibility, and threat model;
5. hardware selection;
6. final recommendation.

## Decision-change protocol

A decision change must state:

- prior decision;
- new evidence;
- affected issues, files, experiments, and receipts;
- operator approval;
- whether prior results require invalidation or rerun.
