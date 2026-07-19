# Public and Licensed Source Registry

## Source policy

Every external input used to define, implement, or evaluate work must be recorded here or in a versioned workload manifest.

Minimum fields:

- source ID;
- title and publisher/owner;
- URL or stable identifier;
- retrieval date;
- version, tag, commit, or document date;
- license or permitted-use basis;
- exact purpose in this project;
- fact posture: verified, author-reported, inferred, or unverified;
- local checksum when an artifact is downloaded.

## Initial sources

| ID | Source | Purpose | License/posture |
|---|---|---|---|
| SRC-001 | `https://github.com/earendil-works/pi` | Canonical Pi runtime source and first-party documentation | MIT repository; verify file-specific notices |
| SRC-002 | `https://github.com/earendil-works/pi/blob/main/packages/coding-agent/package.json` | Current package identity, dependencies, and Node engine requirement | First-party source |
| SRC-003 | `https://nodejs.org/` | Node.js runtime documentation and releases | Public first-party documentation |
| SRC-004 | `https://www.kernel.org/` | Linux kernel documentation and release identity | Public first-party documentation |
| SRC-005 | `https://www.armbian.com/` | Community operating-system images and board-support status | Public project documentation; support level must be time-bounded |
| SRC-006 | `https://www.raspberrypi.com/documentation/` | Reference-platform hardware and software documentation | Public vendor documentation |
| SRC-007 | `https://github.com/hummbl-dev/research-source-packets/issues/13` | Public Pi adoption evidence coordination | HUMMBL public research issue; not proof of implementation by itself |
| SRC-008 | `https://github.com/hummbl-dev/research-source-packets/issues/16` | Public ARM64 compatibility/adverse-evidence plan | HUMMBL public research issue; findings require reproduction |

## Rules for adding sources

- Prefer first-party technical documentation, source code, standards, and reproducible artifacts.
- Do not treat an issue, blog post, marketing page, benchmark claim, or AI summary as self-proving.
- Record historical failures as failure classes unless retested on the current version.
- Preserve exact versions and retrieval dates for volatile information.
- Review licenses before copying code, data, documentation, images, or fixtures.
- Do not add private URLs, private-repository references, or confidential source descriptions.

## Synthetic sources

Synthetic fixtures must record:

- generator source and version;
- generation command and seed;
- intended planted behaviors or defects;
- checksum;
- confirmation that no private corpus was used.
