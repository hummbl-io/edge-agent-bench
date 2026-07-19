# Edge Agent Bench

Private clean-room repository for governed edge-agent compatibility, reliability, security, recovery, and workload-economics experiments.

## Mission

Determine which bounded agent workloads belong on which machines, under what authority, at what cost, and with what recovery path.

The first candidate is Pi CLI on ARM64 Linux. Pi, Orange Pi, Raspberry Pi, and any other runtime or board remain candidates—not architectural dependencies.

## Current phase

**Clean-room bootstrap.**

No runtime experiments, benchmark fixtures, hardware-specific instructions, package installations, or hardware purchases are authorized until issue #2 is reviewed and merged.

## Program issues

- #1 — Edge Agent Bench v0.1 parent epic
- #2 — ownership, clean-room, source, and exclusion foundation
- #3 — repository security, access control, branch protection, and agent workflow
- #4 — workloads, hypotheses, metrics, controls, and falsification gates
- #5 — public and synthetic benchmark workload suite

## Required read order

1. [`OWNERSHIP.md`](OWNERSHIP.md)
2. [`CLEAN_ROOM.md`](CLEAN_ROOM.md)
3. [`EXCLUDED_MATERIALS.md`](EXCLUDED_MATERIALS.md)
4. [`BACKGROUND_IP.md`](BACKGROUND_IP.md)
5. [`PUBLIC_SOURCES.md`](PUBLIC_SOURCES.md)
6. [`SECURITY.md`](SECURITY.md)
7. [`AGENTS.md`](AGENTS.md)
8. [`DECISIONS.md`](DECISIONS.md)
9. [`RECEIPTS/README.md`](RECEIPTS/README.md)
10. [`docs/AGENT_HANDOFF.md`](docs/AGENT_HANDOFF.md)

## Clean-room boundary

This project is legally, commercially, technically, and operationally separate from PeptideCheck.

It does not use or claim rights in PeptideCheck, Dan Matha materials, private product source, firmware, hardware designs, BOMs, patents, validation methods, data, prompts, contacts, or commercial plans.

Inputs must be public, properly licensed, or independently generated and recorded.

## Initial research lanes

After the governance gates pass, the program may evaluate:

- interactive, JSON, and RPC agent-runtime modes;
- existing-hardware no-purchase controls;
- ARM64 dependency compatibility;
- provider and data-egress security;
- bounded repository and log workloads;
- process interruption and recovery;
- power, thermals, memory, storage, and network behavior;
- workload-based platform selection;
- reproducible node images and fleet primitives in later phases.

## Decision doctrine

- Workload before hardware.
- Correctness and safety before cost.
- Existing hardware is the first control.
- Naming symmetry receives zero technical weight.
- Negative, defer, reject, and no-purchase results are valid successes.
- One successful run is not reproducibility.
- Process exit status is not the same as semantic success.

## Contributing

External contribution is not open by default. Read [`CONTRIBUTING.md`](CONTRIBUTING.md) and the governing issue before making changes.

## Status

Private research repository. No public release, certification, product, or commercial claim is authorized by this repository.
