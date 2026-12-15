---
name: project-test-case
description: Derive Test Cases from the FSD into docs/test-cases/ (one file per sub-feature) and the index docs/test-cases.md, one sub-feature at a time, each list confirmed by the runner. Any division may run it, after project-task, and again after the FSD changes.
disable-model-invocation: true
---

# Project test case

The agent proposes, the person running the skill decides. Each sub-feature in the FSD is turned into Test Cases derived from the FSD alone (flows, `Aturan Bisnis`, `Field dan Validasi`, `State dan Transisi`, `Edge Case dan Error`, `Kriteria Penerimaan`, and `Aktor dan Hak Akses`), confirmed by the runner, and written one file per sub-feature. The `dev` Tickets are only referenced. `docs/test-cases.md` is the overview of every Test Case and the Coverage of every `BR-NNN`. Any division may run this skill.

## Language

- Talk to the runner in Indonesian. Every file written into the project is in Indonesian.
- Use the terms in `glossary.md`: Test Case, Prioritas Test Case, Daftar Test Case. No synonyms such as "skenario". File names are lowercase kebab-case.

## Templates

| Project path | Template |
|---|---|
| `docs/test-cases.md` | `templates/docs/test-cases.md` |
| `docs/test-cases/f-NN-NN-<slug>.md` | `templates/docs/test-cases/test-case.md` |

Both templates belong to this skill; `project-setup` does not copy them, so `docs/test-cases.md` does not exist before this skill runs. Follow each template exactly: same headings, same fields, same order, nothing added. The detail template's `### TC-…` block repeats once per Test Case. A field with no answer holds the sentence its placeholder names ("Tidak ada.").

## Test Cases

| Item | Rule |
|---|---|
| Path | `docs/test-cases/f-NN-NN-<slug>.md`, one per sub-feature, flat; `<slug>` is the sub-feature name in lowercase kebab-case. `F-00.NN` has no file |
| ID | `TC-<feature>.<sub-feature>-<seq>`, e.g. `TC-01.02-01`; never renumbered or reused. A new Test Case takes the highest sequence for its sub-feature plus one, `revoked` ones included |
| Block title | `### TC-NN.NN-NN <title>` |
| Field order | `Rujukan`, `Prioritas`, `Tipe`, `Status`, `Prasyarat`, `Langkah`, `Data Uji`, `Hasil yang Diharapkan`, `Kondisi Akhir`, `Catatan` |
| `Rujukan` | every `BR-NNN` the Test Case checks and the ID of every `dev` Ticket that implements it (from `docs/tasks.md`); an edge case with no `BR-NNN` is cited by a quote of its FSD text |
| `Prioritas` | `P1` main flow and business rules of a `must` feature; `P2` negative tests and edge cases of a `must` feature, and main flow of a `should` feature; `P3` the rest. The agent proposes, the runner confirms |
| `Tipe` | `fungsional`, `negatif`, or `keamanan` (access rights from `Aktor dan Hak Akses`) |
| `Status` | this skill writes `draft` and `revoked`, never `ready`; only a reviewer sets `ready`, in the detail file and the index in the same edit |
| `Langkah` | numbered, one observable action per step |
| `Data Uji` | specific values, never "valid data" |
| `Hasil yang Diharapkan` | measurable, checkable |
| `Catatan` | "Tidak ada." by default; a `revoked` Test Case holds the date, reason and replacement ID, e.g. `2026-12-15: BR-004 berubah; diganti TC-01.02-05.` |

Test Cases are never deleted. Every non-`F-00` sub-feature has at least one non-`revoked` Test Case, and every `BR-NNN` of it is cited by at least one non-`revoked` Test Case.

## Process

### 1. Check

- `glossary.md` and `docs/project.md` exist. If absent, stop and tell the user to run `project-setup`.
- `docs/fsd.md` exists. If absent, stop and tell the user to run `project-fsd`.
- `docs/tasks.md` exists. If absent, stop and tell the user to run `project-task`.
- If `docs/fsd.md` has `Status` `draft`, warn the runner and continue.
- Read `docs/project.md`, `glossary.md`, every ADR in `architectures/adr/` (the `NNNN-<slug>.md` files; `README.md` holds the template), `docs/fsd.md`, `docs/prd.md` (for feature priority), `docs/tasks.md` and the `dev` Ticket files, and, if they exist, `docs/test-cases.md` and every file under `docs/test-cases/`.
- Compare the FSD with the existing Test Cases:
  - A sub-feature (not `F-00.NN`) with no non-`revoked` Test Case, or a `BR-NNN` that no non-`revoked` Test Case cites, is **uncovered**.
  - A Test Case is **stale** when (a) a `Riwayat Perubahan` line in `docs/fsd.md` is dated after the file's last change (`git log -1 --format=%cs -- <file>`; the date of the last `Catatan` or edit if the Project is not in git), or (b) comparing content shows its `BR-NNN` is gone or changed, its quoted edge case or `Kriteria Penerimaan` no longer matches, or its sub-feature left the FSD.

Done when the uncovered sub-features and rules and the stale Test Cases are known. The **queue** is every sub-feature with something uncovered or stale: must features first, then should, then could, PRD order within each priority. `F-00` is skipped.

### 2. Propose each sub-feature

For each sub-feature in the queue:

1. Derive the Test Cases from its FSD section and `Aktor dan Hak Akses`, without waiting for the `dev` Tickets.
2. Show the runner the proposed list: ID, title, `Tipe`, `Prioritas`, and the `BR-NNN` each covers. Ask only what cannot be derived, one question at a time, recommended answer first, with the reason.
3. Apply corrections until the runner confirms the list, then write all Test Cases of the sub-feature at once from the template.

Stale Test Cases:

- `draft`: change the block in place to match the FSD; the ID stays.
- `ready`: leave the content as it is, set `Status` to `revoked`, write the change as a new Test Case, and fill `Catatan` as in the table above.
- `BR-NNN` or sub-feature left the FSD: set `Status` to `revoked`, whatever it was, and fill `Catatan` with the date and reason, and a replacement ID only if one is written; keep the file.

The Test Cases need a change to the FSD (an edge case whose behavior is not stated): stop. Keep the files already written, run step 3 for them, and tell the user to run `project-fsd`, then run `project-test-case` again to resume. A domain term that settles goes into `glossary.md`, following the template in its header comment. The definition says what the term is, not what it does.

Done per sub-feature when the runner confirms its list and the file is written. Done for the step when every non-`F-00` sub-feature has a file, every `BR-NNN` is cited by a non-`revoked` Test Case, and no `{{` remains in any file.

### 3. Index

Write `docs/test-cases.md` from its template, replacing the whole file: `## Project` copied from `docs/project.md` (`Peserta` as one comma-separated line of emails), `## Arti Kode` as in the template, `## Test Data Global` taken from the old index when there is one and otherwise left with empty cells, `## Coverage` with one row per non-`F-00` sub-feature in FSD order (`BR ter-cover/total` and the count of non-`revoked` Test Cases; "Tidak ada BR." when the sub-feature has no BR), and `## Test Case` with one row per Test Case block, in ID order, every cell copied from the detail file, `Status` included. `revoked` rows stay but are not counted in Coverage.

Then run the self-check with shell commands and report each result:

- no `{{` in `docs/test-cases.md` or `docs/test-cases/`;
- no duplicate `TC-` ID;
- no `Status` `ready` written by this skill;
- every index row has a block in its detail file, and every block has a row;
- every non-`F-00` sub-feature has a file, and `F-00` has none.

Done when every check passes. Report the Test Cases written, changed and revoked this session, and name the next step: a reviewer marks Test Cases `ready` by hand.
