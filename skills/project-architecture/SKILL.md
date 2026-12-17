---
name: project-architecture
description: Propose architectures/ (overview, stack, domain model, data model) from the FSD one file at a time, each confirmed by the tech lead, plus technical ADRs. Run after project-fsd.
disable-model-invocation: true
---

# Project architecture

The agent proposes, the tech lead decides. Each of the four files in `architectures/` is derived from the PRD, the FSD, the ADRs and any existing code, written to disk, and confirmed by the tech lead as reviewed and correct before the next file starts.

## Language

- Talk to the tech lead in Indonesian. Every file written into the project is in Indonesian.
- Use the terms in `glossary.md`. Table and column names in `data-model.md` are lowercase snake_case.
- Every diagram is a fenced `mermaid` code block, never an image or ASCII art.

## Files

In this order; each builds on the ones before it.

| Project path | Template | Holds |
|---|---|---|
| `architectures/overview.md` | `templates/architectures/overview.md` | system context, apps under `apps/`, integrations, Fondasi sub-features |
| `architectures/stack.md` | `templates/architectures/stack.md` | per app: technology per layer, non-functional targets |
| `architectures/domain-model.md` | `templates/architectures/domain-model.md` | entities, aggregates, relations, state machines |
| `architectures/data-model.md` | `templates/architectures/data-model.md` | ERD and tables |

Follow each template exactly: same headings, same fields, same order, nothing added. Repeated blocks (`## {{nama app}}`, `### {{nama_tabel}}`, table rows) repeat as often as needed. `Tanggal` is the date the file was last written or confirmed. A section with no answer holds "Belum diputuskan."

The `Container` table in `overview.md` names each app's technology, so settle the technology per app while writing `overview.md`; `stack.md` then adds versions and the remaining layers, in one `## {{nama app}}` section per app, named as in `Container`; a layer two apps share (a database, CI) appears in each app's section.

Endpoint paths, payloads and schemas belong to `project-contract`. `overview.md` names which `contracts/http/<service>.openapi.yaml` covers each integration, not its content.

## Process

### 1. Check

- `glossary.md` exists. If absent, stop and tell the user to run `project-setup`.
- `docs/fsd.md` exists. If absent, stop and tell the user to run `project-fsd`. If its `Status` is `draft`, warn the user that the FSD is not approved yet and continue.
- Read `glossary.md`, every ADR in `architectures/adr/` (the `NNNN-<slug>.md` files; `README.md` holds the template, not an ADR), `docs/prd.md`, `docs/fsd.md`, and the four files in `architectures/`.
- `apps/` holds code: read its manifests (`package.json`, `go.mod`, `pyproject.toml`, ...), folder structure, and any schema or migration files. Existing code is the default answer: proposals follow its stack and structure unless the tech lead decides to change them through an ADR.
- Any of the four files exists: list the `Riwayat Perubahan` lines in `docs/prd.md` and `docs/fsd.md` dated on or after the newest `Tanggal` among them; a line dated on that `Tanggal` itself counts only if the files do not reflect it yet. These are upstream changes the files may not reflect yet; show them to the tech lead before step 2, and propose the changes they need in the files they touch.
- List every ADR whose `Konsekuensi` has an `architectures/ perlu diubah: <file>, <file>: <what changes>` line. Each named file that does not cite the ADR yet has a **pending ADR change**; that file is not done until the change is applied and the file cites the ADR.

Done when each of the four files is marked absent or present, the upstream changes and the pending ADR changes are known, and the stack and structure of any existing code is known.

### 2. Propose each file

For each file, in order:

1. Present: propose its pending ADR changes first, if any. Then ask the tech lead whether it has been reviewed and is correct. Yes means the file is done and its `Tanggal` becomes today; otherwise take the corrections and go to step 4.
2. Absent: derive every section from the sources. Ask the tech lead only what cannot be derived, one question at a time, recommended answer first, with the reason.
3. Write the file, then ask the tech lead to review it and say whether it is correct.
4. Apply corrections and ask again, until the tech lead confirms.

While proposing:

- A decision that meets the three conditions in `architectures/adr/README.md` and is confirmed by the tech lead goes into an ADR with `Cakupan: architecture`, `Pemutus: tech lead`, `Sumber: sesi arsitektur YYYY-MM-DD`. `stack.md` cites it in the `ADR` column.
- Every version in `stack.md` is checked against its source (`npm view <package> version`, the official release page) at the time of writing; a version that cannot be checked is written as "perlu dicek".
- A domain term that settles goes into `glossary.md`, following the template in its header comment. The definition says what the term is, not what it does.
- Technical work that features need before they can be built and that no FSD sub-feature owns (initial migration, auth middleware, app scaffolding) goes into the `Fondasi` table of `overview.md` as sub-features of the reserved feature `F-00`: `F-00.01`, `F-00.02`, ...; a new row takes the highest number plus one, and an existing ID is never renumbered or reused. `Fondasi` holds "Tidak ada." when the tech lead confirms there is none.
- A decision that also touches product behaviour, compliance or personal data (a retention period, who may see what): write it as its own ADR, separate from the technical decisions around it, so that a rejection by the PM supersedes only that decision. Ask the tech lead to choose, recommended answer first:
  - **Decide now**: write the ADR and add a line to its `Konsekuensi`: `FSD perlu diubah: <F-NN.NN>, <what changes>`, or `<F-NN>` when the change is to the whole feature. `project-fsd` applies it on its next run.
  - **PM first**: stop, as in the next bullet, so the PM/BA settles it in the FSD before the architecture builds on it.
- The architecture needs a change to the FSD or PRD (a business rule that cannot be built, a missing feature): stop. Keep the confirmed files, tell the user to run `project-fsd` (or `project-grilling` and `project-prd` for a PRD change), then `project-architecture` again to resume.

Done per file when the tech lead confirms it is reviewed and correct and no `{{` remains in it. Done for the step when all four are confirmed and they agree with each other and the sources: every entity uses its `glossary.md` term, every state machine cites `BR-NNN` IDs that exist in `docs/fsd.md`, every table in `data-model.md` belongs to an entity or aggregate in `domain-model.md`, or its `Keterangan` marks it as a technical table and names its owner (for example a session table), and every app in `overview.md` has its own section in `stack.md`.

### 3. Close

List every `Pertanyaan Terbuka` entry in `docs/prd.md` and `docs/fsd.md` addressed to the tech lead, each with where it is now answered (an `architectures/` file or `ADR-NNNN`) or "belum terjawab". Also list every ADR with a `FSD perlu diubah:` line. Tell the PM/BA to run `project-fsd` to apply those changes and clear the answered FSD entries; answered PRD entries are cleared at the next `project-grilling` and `project-prd` run.

Name the ADRs written this session and the next step: `project-contract`, run by the tech lead.
