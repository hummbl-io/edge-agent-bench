# Contributing

## Before contributing

A contributor must:

1. have repository access approved and recorded;
2. read the ownership, clean-room, exclusions, security, agent, and source policies;
3. disclose relevant background IP and outside-project conflicts;
4. have written contribution/IP terms before substantive work;
5. work from an approved issue with clear acceptance criteria.

External contribution is not open by default.

## Issue requirements

A substantive issue must define:

- problem and bounded objective;
- dependencies and gates;
- allowed and prohibited scope;
- sources and licenses;
- security and data-egress considerations;
- validation method;
- receipt and review requirements;
- pass, inconclusive, fail, defer, or reject criteria.

## Pull request requirements

PRs must include:

- linked issue;
- summary and rationale;
- files and behavior changed;
- source/provenance notes;
- clean-room attestation;
- security and privacy impact;
- commands and validation results;
- adverse findings and unresolved risks;
- receipt path;
- rollback or quarantine plan where applicable.

## Clean-room checklist

Before opening a PR, confirm:

- [ ] No excluded material was accessed, used, or reproduced.
- [ ] The worktree and parent directories contained no unrelated private project context.
- [ ] External inputs are recorded in `PUBLIC_SOURCES.md` or fixture manifests.
- [ ] Third-party licenses permit the use.
- [ ] No secrets or sensitive personal data are present.
- [ ] Generated output was reviewed for accidental confidential content.

## Commit and branch conventions

- Use `main` as the default branch.
- Use descriptive branch names: `docs/`, `bootstrap/`, `test/`, `feat/`, `fix/`.
- Do not put agent or vendor names in branch names or authorship trailers.
- Stage only intended files.
- Keep commits coherent and reviewable.
- Do not force-push shared branches without explicit approval.

## Review

Reviewers should verify:

- scope and dependencies;
- clean-room provenance;
- source quality and license posture;
- security boundaries;
- validation reproducibility;
- failure and adverse evidence;
- conclusion-to-evidence fit;
- receipt completeness.

The implementer should not be the only substantive reviewer when another qualified reviewer is available.

## Contamination or security concern

Stop work, quarantine outputs, and open a bounded private issue without pasting sensitive content. Do not attempt to sanitize and continue silently.
