# Clean-Room Development Protocol

## Founding record

`hummbl-dev/edge-agent-bench` was created as a new private repository and verified empty on 2026-07-10 before bootstrap. It was not forked from PeptideCheck or another product repository, and no repository history was imported.

## Allowed inputs

Work may use only:

- public information from identified sources;
- material under a documented license that permits the intended use;
- independently generated requirements, code, data, fixtures, and designs;
- operator-owned background IP explicitly listed in `BACKGROUND_IP.md`;
- synthetic fixtures whose generation method and provenance are recorded.

## Prohibited inputs

Do not use, copy, summarize into implementation requirements, adapt, or expose:

- PeptideCheck files or git history;
- Dan Matha's confidential materials;
- private firmware, schematics, optical designs, BOMs, validation protocols, claims, data, prompts, contacts, or commercial plans;
- private content from any unrelated HUMMBL product repository unless separately authorized and licensed;
- confidential details remembered from another project as a design shortcut.

The complete exclusion list is maintained in `EXCLUDED_MATERIALS.md`.

## Workspace isolation

Agents and contributors must:

- work from a checkout containing only this repository and explicitly approved public/synthetic inputs;
- avoid parent directories containing unrelated private repositories or instruction files;
- never mount PeptideCheck or other excluded workspaces into containers, prompts, context windows, search indexes, or tool roots;
- use disposable directories for patching, interruption, corruption, and recovery tests;
- verify the current working directory and mounted paths before running an agent.

## Source-before-implementation rule

Before implementing a requirement, record its source in `PUBLIC_SOURCES.md` or an experiment-specific manifest. Unsupported recollection is not an acceptable source.

When a contributor cannot distinguish public knowledge from confidential prior exposure, the contributor must stop and escalate. The requirement should be re-derived from clean public sources by a person or agent that has not relied on the excluded material.

## Similarity review

A design that resembles another private project is not automatically contaminated, but it requires review. The author must show:

- the public or independently generated source path;
- the problem statement developed for this project;
- the absence of copied implementation or confidential requirements;
- material differences in purpose, market, data, and architecture where relevant.

## Interfaces with excluded projects

Future interoperability is permitted only through a separately approved black-box interface that:

- is documented without disclosing protected implementation details;
- has written authorization from the relevant rights holders;
- states ownership, permitted use, security, data, and support responsibilities;
- is recorded as a decision and receipt.

## Review gate

Every PR must attest that:

- no excluded materials were used;
- every external source is recorded;
- fixtures are public, licensed, or synthetic;
- the workspace was isolated;
- generated output was reviewed for accidental confidential content.

A negative finding blocks merge until the material is removed and provenance is repaired.
