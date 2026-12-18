---
name: project-task
description: Break the PRD, FSD, architectures/ and contracts/ into small dev Tickets in docs/tasks/dev/ and the PM's index docs/tasks.md, one feature at a time, each confirmed by the PM. Run after project-contract, and again after the PRD or FSD changes.
disable-model-invocation: true
---

# Project task

The agent proposes, the PM decides. Each sub-feature, from the FSD and from the `Fondasi` table in `architectures/overview.md`, is broken into Tickets for the `dev` division, derived from the PRD, the FSD, `architectures/` (including its ADRs) and `contracts/`, confirmed by the PM, and written one file per Ticket. `docs/tasks.md` is the PM's overview of every Ticket. This version writes Tickets for `dev` only.

## Language

- Talk to the PM in Indonesian. Every file written into the project is in Indonesian.
- Use the terms in `glossary.md`. File names are lowercase kebab-case.

## Templates

| Project path | Template |
|---|---|
| `docs/tasks.md` | `templates/docs/tasks.md` |
| `docs/tasks/<division>/<app>/<feature>/f-NN-NN-<app>-NN-<slug>.md` | `templates/docs/tasks/ticket.md` |

Both templates belong to this skill; `project-setup` does not copy them, so `docs/tasks.md` does not exist before this skill runs. Follow each template exactly: same headings, same fields, same order, nothing added. A field or section with no answer holds the sentence its placeholder names ("Tidak ada."); `Penanggung Jawab` is the exception and stays empty.

## Tickets

| Item | Rule |
|---|---|
| Path | `docs/tasks/<division>/<app>/<feature>/f-NN-NN-<app>-NN-<slug>.md`: one folder per app under the division, also when the project has one app, then one folder per feature under the app; no deeper subfolders |
| `<feature>` | lowercase kebab-case from the feature's `Nama` in the `Fitur` table of `docs/prd.md`, `fondasi` for `F-00`; also the branch name `feat/<feature>`. Set when the feature's first Ticket is written and never renamed, even when the `Nama` changes. A feature's existing folder is the one whose Ticket files start with its `f-NN-`; a new app folder for that feature uses the same slug |
| First and second `NN` | the sub-feature's ID: `F-03.02` gives `f-03-02`; `F-00.NN` for a `Fondasi` row |
| `<app>` | the Ticket's `Aplikasi`, its folder name under `apps/`; the same name in the folder and the file name |
| Last `NN` | two digits from `01`, the Ticket's order within its sub-feature, app and division; blockers first |
| `<slug>` | lowercase kebab-case from the title |
| ID | `<division>/f-NN-NN-<app>-NN`, e.g. `dev/f-01-02-api-01`; never renumbered or reused. A new Ticket takes the highest last number for its sub-feature, app and division plus one |
| `ID Project`, `Project` | `ID Project` and the name from `docs/project.md` |
| `Status` | `todo`, `in-progress`, `blocked`, `review`, `done`; a new Ticket is `todo` |
| `Aplikasi` | one folder under `apps/`, as listed in `architectures/overview.md` |
| `Rujukan` | the `F-NN.NN`, every `BR-NNN` the Ticket enforces, any `ADR-NNNN` that constrains it, and `skeleton.md: <app>` when its Aplikasi uses a Skeleton |
| `Operasi Kontrak` | `<service>: <operationId>` for each operation in `contracts/http/<service>.openapi.yaml` the Ticket implements or calls; `<service>: <METHOD> <path>` when the operation has no `operationId`; "Tidak ada." when none |
| `Diblokir oleh` | IDs of the Tickets that must be `done` first, from any division; no cycles |
| `Penanggung Jawab` | written empty; whoever picks up the Ticket fills it by hand, in any form. This skill neither fills nor checks it |

Size: one Aplikasi, done in one working day or less. Every `Kriteria Penerimaan` line names the `BR-NNN` it checks, and the operation it uses when there is one. A Ticket that spans two apps or more than a day is split. Groundwork several features need (a migration, an auth middleware) belongs to its `Fondasi` sub-feature; the Tickets that need it list its Ticket in `Diblokir oleh`. Groundwork with no `Fondasi` row needs a change to `architectures/`.

The Ticket file is the source of truth for `Status`. Whoever changes a Ticket's `Status` also changes its `Status` cell in `docs/tasks.md` in the same edit; every run of this skill rebuilds the index from the Ticket files anyway.

## Process

### 1. Check

- `glossary.md` exists. If absent, stop and tell the user to run `project-setup`.
- `docs/project.md` exists. If absent, stop and tell the user to run `project-setup`.
- `contracts/README.md` exists. If absent, stop and tell the user to run `project-contract`.
- Read `docs/project.md`, `glossary.md`, every ADR in `architectures/adr/` (the `NNNN-<slug>.md` files; `README.md` holds the template, not an ADR), `docs/prd.md`, `docs/fsd.md`, the five files in `architectures/`, everything in `contracts/`, and, if they exist, `docs/tasks.md` and every Ticket file under `docs/tasks/`.
- List the divisions: the folders under `docs/tasks/`. If `docs/tasks/dev/` is absent, it is created in step 3. A `docs/tasks/dev/<app>/<feature>/` folder is created with its first Ticket.
- List the `Riwayat Perubahan` lines in `docs/prd.md` and `docs/fsd.md` dated after the newest `Tanggal` in `contracts/README.md` (a `Daftar Service` row's `Tanggal`, or the date on its `Tidak ada service.` line). If any exist, the contract may not reflect them: show them and ask the PM, recommended answer first, whether to stop so the tech lead runs `project-architecture` and `project-contract` first, or to continue and leave `Operasi Kontrak` for the affected Tickets as "Tidak ada." with the reason in `Catatan`.
- Compare the sources with the existing `dev` Tickets:
  - A sub-feature in the FSD or in `Fondasi` with no `dev` Ticket, or a `BR-NNN` in the FSD that no `dev` Ticket's `Rujukan` cites, is **uncovered**.
  - A Ticket whose `Tujuan` or `Kriteria Penerimaan` no longer matches the FSD, whose cited `BR-NNN` or operation no longer exists, or whose sub-feature left the FSD or `Fondasi`, is **stale**.

Done when the divisions, the uncovered features and rules, and the stale Tickets are known. The **queue** is every feature with something uncovered or stale: `F-00` first, then must, then should, then could, PRD order within each priority.

### 2. Propose each feature

For each feature in the queue:

1. Derive the Tickets per sub-feature from its FSD section (flows, `Aturan Bisnis`, `Field dan Validasi`, `State dan Transisi`) or its `Fondasi` row, the operations tagged with its `F-NN.NN` in `contracts/`, the tables in `architectures/data-model.md` (a `Bawaan` table already exists in the app; a Ticket builds only what is `Tambahan` or `Diubah`), and the apps in `architectures/overview.md`.
2. Show the PM the proposed list: ID, title, Aplikasi, the `BR-NNN` and operations each covers, and `Diblokir oleh`. Ask only what cannot be derived, one question at a time, recommended answer first, with the reason.
3. Apply corrections until the PM confirms the list, then write each Ticket from its template.

Stale Tickets:

- `todo`: change the file in place to match the sources.
- Any other status: leave its content as it is. Write the change as a new Ticket, and add a dated `Komentar` to the old one that names the new Ticket's ID and what changed.
- Sub-feature left the FSD or `Fondasi`: ask the PM, recommended answer first. A `todo` Ticket may be deleted, and its ID is not reused; any other Ticket keeps its file and gets a dated `Komentar` saying the sub-feature was removed.

The Tickets need a change to the PRD, FSD, `architectures/` or `contracts/` (a rule with no operation, an operation with no table): stop. Keep the Tickets already written, run step 3 for them, and tell the user which skill to run: `project-grilling` and `project-prd`, `project-fsd`, `project-architecture`, or `project-contract`. Then run `project-task` again to resume. A domain term that settles goes into `glossary.md`, following the template in its header comment. The definition says what the term is, not what it does.

Done per feature when the PM confirms its Tickets and they are written. Done for the step when every sub-feature in the FSD and in `Fondasi` has at least one `dev` Ticket, every `BR-NNN` in the FSD is cited by a `dev` Ticket, every operation in `contracts/` appears in some Ticket's `Operasi Kontrak`, every ID in `Diblokir oleh` exists with no cycle, and no `{{` remains in any Ticket.

### 3. Index

Write `docs/tasks.md` from its template, replacing the whole file: `## Project` copied from `docs/project.md` (`Peserta` as one comma-separated line of emails), `## Arti Kode` as in the template, then one `## <division>` section per folder under `docs/tasks/`, in folder-name order. Each section's table has one row per Ticket file in that folder's app and feature folders, in ID order, every cell copied from the Ticket file, `Status` included. A division with no Tickets holds the sentence "Belum ada Tiket." instead of a table. Remove `.gitkeep` from `docs/tasks/dev/` once it holds an app folder.

Then give the PM the path `docs/tasks.md` and the number of Tickets per feature, and ask the PM to confirm. The confirmation lives in this session; `docs/tasks.md` has no `Status` field.

Done when every Ticket file has a row that matches it, every row has a file, and the PM confirms. Report the Tickets written, changed and deleted this session, and name the next step: the dev division picks up `todo` Tickets whose `Diblokir oleh` Tickets are all `done`.
