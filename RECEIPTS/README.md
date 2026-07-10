# Execution Receipts

Receipts are durable records of what was attempted, what actually happened, and what remains uncertain. A receipt is evidence of execution, not proof that a claim is universally true.

## File naming

Use:

`YYYY-MM-DD-<issue>-<short-slug>.md`

Example:

`2026-07-10-2-clean-room-bootstrap.md`

## Required fields

```markdown
# <Receipt title>

- Date/time:
- Operator:
- Issue:
- Pull request:
- Repository:
- Branch:
- Commit(s):
- Environment/host:
- Scope:
- Sources:
- Files changed:
- Commands/actions:
- Validation results:
- Process exit status:
- Semantic result:
- Clean-room attestation:
- Security/redaction notes:
- Reviewer:
- Unresolved risks:
- Final posture: PASS | PASS_WITH_LIMITS | INCONCLUSIVE | FAIL | DEFER | REJECT
```

## Experiment additions

Runtime and hardware experiment receipts must also include:

- board/host model and revision;
- architecture and RAM;
- storage medium;
- power supply and measurement method;
- OS image, checksum, bootloader, kernel, and libc;
- runtime and package-manager versions;
- agent runtime, provider, and model;
- network condition;
- workload and fixture IDs;
- repetitions;
- latency, memory, CPU, power, thermal, storage, and cost results where applicable;
- process exit status separately from semantic success;
- produced artifact hashes;
- failure and recovery behavior.

## Clean-room attestation

Every receipt must affirm one of:

- `No excluded material was accessed or used.`
- `Potential contamination detected; work stopped and outputs quarantined.`

Do not paste excluded content into the receipt.

## Security

- Redact secrets and sensitive paths.
- Identify every redaction.
- Prefer hashes and bounded summaries over full prompt/response capture.
- Do not commit private model-provider payloads unless explicitly approved and sanitized.

## Review

The reviewer verifies:

- scope matches the issue;
- sources and licenses are recorded;
- commands/results are internally consistent;
- failure evidence is not omitted;
- clean-room and security attestations are credible;
- conclusions are no broader than the evidence.
