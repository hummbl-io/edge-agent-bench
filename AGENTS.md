# Agent Instructions

These instructions apply to every agent, model, coding assistant, automation, and human operator working in this repository.

## Authority order

1. Explicit operator instruction
2. Executed legal or ownership agreement
3. Repository security, ownership, and clean-room policies
4. Approved GitHub issue and acceptance criteria
5. This file
6. Tool or model defaults

A lower source may not override a higher source.

## Mission

Develop a vendor-neutral, evidence-backed system for evaluating agent runtimes on ARM64 and other edge hardware across compatibility, correctness, security, privacy, reliability, recovery, power, thermals, cost, and operator burden.

## Current phase

The repository is in **clean-room bootstrap**.

Immediate authorized task:

- implement and review issue #2.

After #2 merges:

- issue #3 and issue #4 may proceed;
- issue #5 proceeds after the charter in #4 is approved;
- runtime, baseline, threat-model, and hardware-selection execution remain gated.

Do not skip gates because a task appears technically easy.

## Hard exclusions

Read and obey `CLEAN_ROOM.md` and `EXCLUDED_MATERIALS.md` before work.

Never use or access PeptideCheck or Dan Matha materials. Never use private content from another project without documented authorization and license. Do not search nearby private repositories for context.

If excluded content appears in context, stop, do not reproduce it, and report the contamination risk in a bounded manner.

## Workspace rules

Before running tools:

1. confirm repository full name and branch;
2. inspect `git status`;
3. confirm the working directory and parent directories do not expose excluded repositories or instructions;
4. confirm only approved fixtures and sources are mounted;
5. use a disposable workspace for mutation or destructive tests.

Do not modify unrelated user files. Do not use `git add -A` in a mixed worktree.

## Issue-first execution

Every substantive change must map to an open issue with:

- objective;
- dependencies;
- allowed scope;
- acceptance criteria;
- evidence and receipt requirements.

When requirements conflict, stop and comment on the governing issue rather than guessing.

## Branch and PR policy

- Default branch: `main`.
- Use descriptive branches such as `bootstrap/...`, `docs/...`, `test/...`, `feat/...`, or `fix/...`.
- Do not use agent names in branch names or commit attribution.
- Do not direct-push substantive changes to protected `main` after bootstrap.
- Open a PR with scope, rationale, source/provenance, security impact, validation, caveats, and linked issue.
- Separate implementation and review where practical.

## Source policy

Before using an external fact, package, fixture, design, or command:

- record it in `PUBLIC_SOURCES.md` or a workload manifest;
- prefer first-party source code, official documentation, standards, and reproducible artifacts;
- record version, retrieval date, license, and fact posture;
- do not turn author-reported claims into verified facts;
- treat historical failures as failure classes until reproduced on the current version.

## Code and fixture rules

- Public, licensed, or independently generated content only.
- Every fixture needs a manifest and checksum.
- Generated fixtures need generation instructions and seed where applicable.
- Keep workloads platform-neutral until the hardware-selection gate.
- Do not optimize fixtures for a preferred board or runtime.
- Include valid, invalid, adversarial, interruption, and recovery cases.

## Security rules

Read `SECURITY.md` before runtime work.

- No secrets in files, prompts, logs, issues, PRs, or receipts.
- Declare model provider and data egress.
- Pin and review executable dependencies, extensions, skills, and hooks.
- Do not broaden filesystem, shell, network, package-install, or hardware authority without explicit approval.
- No safety-critical hardware control.

## Experiment honesty

Record:

- exact environment identity;
- exact command and version;
- process exit status;
- semantic result;
- latency and resource measurements;
- provider/model and cost where available;
- failures, caveats, redactions, and missing evidence.

Do not claim reproducibility from one successful run. Do not hide failed or adverse results. `Do not purchase`, `defer`, and `unsupported` are valid outcomes.

## Receipt requirement

Every completed task must emit a receipt using `RECEIPTS/README.md` that includes:

- issue and PR;
- branch and commit;
- files changed;
- source references;
- validation commands and results;
- security and clean-room attestation;
- reviewer;
- unresolved risks;
- final posture.

## Claims restrictions

Agents may not claim:

- legal clearance or ownership certainty;
- patent freedom or inventorship;
- certification or conformance;
- production readiness;
- security guarantees;
- broad hardware superiority;
- commercial approval.

Use bounded evidence language and clearly label inference.

## Completion behavior

A task is complete only when:

- acceptance criteria are met or explicitly bounded;
- validation is run;
- adverse findings are preserved;
- receipts are posted;
- the governing issue is updated;
- follow-on work is routed rather than silently assumed.
