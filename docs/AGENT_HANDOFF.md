# Edge Agent Bench — Agent Execution Handoff

## Mission

Build a clean-room, vendor-neutral evidence system for deciding which bounded agent workloads belong on which edge machines, under what authority, at what cost, and with what recovery path.

## Current repository state

- Repository: `hummbl-dev/edge-agent-bench`
- Visibility: private
- Default branch: `main`
- Parent program: issue #1
- Current implementation issue: #2
- Bootstrap branch: `bootstrap/clean-room-foundation`
- Technical runtime work: not yet authorized

## Read order

1. `OWNERSHIP.md`
2. `CLEAN_ROOM.md`
3. `EXCLUDED_MATERIALS.md`
4. `BACKGROUND_IP.md`
5. `PUBLIC_SOURCES.md`
6. `SECURITY.md`
7. `AGENTS.md`
8. `DECISIONS.md`
9. `RECEIPTS/README.md`
10. Governing GitHub issue

## Issue map

### Active foundation

- #1 — program epic
- #2 — clean-room ownership/source/exclusion bootstrap
- #3 — repository security, access, branch protection, and agent workflow
- #4 — workload hypotheses, metrics, controls, and falsification gates
- #5 — public/synthetic workload suite

### Deferred until #2 merges

- existing-hardware Pi baseline;
- ARM64/runtime compatibility;
- security and provider-data-egress threat model.

### Deferred until evidence exists

- hardware selection;
- Orange Pi-specific execution;
- Raspberry Pi-specific execution;
- reproducible image or fleet-node implementation;
- public or commercial artifacts.

## Immediate task

Complete and review issue #2 only.

Expected output:

- governance documents listed in #2;
- explicit clean-room and exclusion boundaries;
- public-source registry;
- agent instructions;
- receipt format;
- initial bootstrap receipt;
- no runtime code, fixtures, hardware setup, or package installation.

## Agent roles

### Implementer

- works only on the approved issue and branch;
- records sources and decisions;
- avoids excluded materials and nearby private workspaces;
- performs consistency checks;
- emits a receipt.

### Reviewer

- reads the complete diff;
- tests links and cross-document consistency;
- searches for accidental PeptideCheck or private-product content;
- verifies no technical work slipped into the governance bootstrap;
- confirms claims are bounded;
- records findings before approval.

### Operator

- approves scope and material decisions;
- controls secrets, accounts, merges, access, and hardware purchases;
- resolves conflicts or contamination concerns;
- does not delegate legal or commercial approval to agents.

## Handoff format

Every agent-to-agent handoff must contain:

```markdown
## Goal
## Governing issue
## Branch / commit
## Completed
## Evidence and sources
## Validation
## Clean-room attestation
## Security/redactions
## Open risks
## Exact next action
## Prohibited next actions
```

## Stop conditions

Stop and escalate when:

- excluded or potentially confidential material appears;
- a requirement lacks a clean public or independent source;
- issue dependencies are unmet;
- tool roots include unrelated private workspaces;
- a secret appears in output;
- a task requires hardware purchase, public disclosure, commercial commitment, or safety-critical control;
- process exit status and semantic result disagree and cannot be reconciled;
- evidence cannot support the requested claim.

## Definition of ready for technical work

Technical execution becomes eligible only after:

- issue #2 is merged;
- issue #3 security/governance controls are verified;
- issue #4 experiment charter is approved;
- issue #5 fixture suite is provenance-reviewed for baseline runs.

## Cross-repository context

Public evidence coordination may cite:

- `hummbl-dev/research-source-packets#13`
- `hummbl-dev/research-source-packets#16`

Do not import private PeptideCheck context. PeptideCheck is mentioned only to define the exclusion boundary.
