# Security Policy

## Scope

This policy governs repository content, agent execution, model-provider use, credentials, dependencies, test workspaces, receipts, and incident response.

## Secrets

Never commit or paste into issues, PRs, prompts, fixtures, logs, or receipts:

- API keys, tokens, passwords, cookies, private keys, recovery codes, or `.env` contents;
- raw authentication headers or provider request dumps;
- private SSH configuration;
- secrets from unrelated repositories or devices.

Use operator-approved secret storage. Tests must reference environment-variable names, not values. Receipts must redact secrets and sensitive paths.

## Workspace isolation

- Run agents from an isolated checkout of this repository.
- Do not place the checkout under a parent directory containing unrelated `AGENTS.md`, private repositories, or secret files.
- Use disposable copies for write, interruption, corruption, and recovery tests.
- Limit filesystem access to the declared workspace.
- Verify mounted volumes and current directory before execution.

## Model providers and data egress

Each experiment must record:

- provider and model;
- local, local-network, or remote inference location;
- categories of data transmitted;
- telemetry posture where known;
- credential source by name only;
- network restrictions;
- retention or training settings when known.

No private product or excluded material may be sent to any provider.

## Tool authority

Default posture:

- read access: bounded to the experiment workspace;
- write access: disposable workspace only;
- shell: minimum commands required by the workload;
- package installation: explicit and reviewed;
- network: explicit destinations where practical;
- hardware control: prohibited unless a later approved issue defines a non-safety-critical test.

Agents may not modify their own governing files, install extensions, broaden tool roots, or change security settings without an approved issue and operator authorization.

## Dependencies and extensions

- Record source, version, license, checksum, and purpose.
- Prefer pinned or lockfile-controlled versions.
- Review native binaries and install scripts.
- Treat extensions, skills, plugins, and package hooks as executable code.
- Do not auto-install unreviewed recommendations from model output.
- Maintain an SBOM or dependency register once runtime code is introduced.

## Logs and receipts

Logs and receipts must:

- exclude secrets and sensitive personal data;
- record enough environment identity for reproduction;
- distinguish process exit status from semantic success;
- identify redactions;
- avoid full prompt or response capture when summaries and hashes suffice;
- be stored only in approved repository paths or external receipt stores.

## Vulnerability reporting

Open a private repository issue labeled or titled `security` without including exploit secrets. For an active compromise:

1. stop affected workloads;
2. revoke or rotate credentials;
3. preserve bounded forensic evidence;
4. notify the operator;
5. identify affected commits, releases, hosts, and receipts;
6. document containment and recovery.

## No safety-critical authority

This project does not authorize autonomous control of UV sources, medical devices, vehicles, industrial equipment, or other safety-critical hardware.
