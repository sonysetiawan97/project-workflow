---
name: project-commit
description: Commit the work in the Project repo with a message from the template, carrying the Ticket IDs, the Project ID and, when AI wrote the work, the AI model as git trailers, and move each finished Ticket to review. Run whenever work in the Project repo is ready to commit.
disable-model-invocation: true
---

# Project commit

Commit the changes in the Project repo, never in `apps/<app>/`: each app has its own repo. The message follows the template, so every commit names the Tickets it finishes and the Project it belongs to, and `git log --grep` finds them later. A commit with no Ticket is allowed, for example after `project-prd`.

## Language

- Talk to the user in Indonesian. The commit message is in Indonesian, except the type (`feat`, `fix`, ...), the trailer keys, the IDs and the model name.
- Use the terms in `glossary.md`.
- Ask every question with a fixed set of answers as selectable options, using your question tool when you have one (for example `AskUserQuestion`); otherwise as a numbered list the user answers with a number. Never make the user type "ya" or "tidak".

## Template

| Output | Template |
|---|---|
| commit message | `templates/commit-message.txt` |

Follow the template exactly: same lines, same order, nothing added.

| Part | Rule |
|---|---|
| `tipe` | `feat` adds content (a document, a section, a Ticket's work); `fix` corrects wrong content; `refactor` restructures without changing meaning; `chore` housekeeping (`.gitignore`, `.gitkeep`, renames) |
| `scope` | the Tickets' sub-feature as `f-NN-NN` when they all share one; else the one area changed: `prd`, `fsd`, `architectures`, `contracts`, `tasks`, `glossary`; else drop `(scope)` |
| `ringkasan` | imperative, lowercase, no closing period; the whole first line at most 72 characters |
| `isi` | why the change was made, wrapped at 72 characters; cite `BR-NNN` and `ADR-NNNN` where they apply |
| `Tiket:` | one line per Ticket this commit finishes, its full ID, e.g. `Tiket: dev/f-01-02-api-01`; no line when there is none |
| `ID-Project:` | `ID Project` from `docs/project.md`; always present |
| `Co-Authored-By:` | only when an AI agent wrote or changed any committed file, including you in this session: the exact name of the model that did, then its provider's noreply email, e.g. `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`; one line per model; no line when no AI wrote the work |

The trailer keys are `Tiket`, `ID-Project` and `Co-Authored-By`, with no space, so `git interpret-trailers --parse` reads them.

## Process

### 1. Check

- The current folder is the Project root: `docs/project.md` exists. If absent, stop and tell the user to run `project-setup`.
- `git status --porcelain` lists changes. If none, stop and say there is nothing to commit.
- Read `docs/project.md`, `glossary.md`, `git status`, and `git diff` plus every untracked file.
- List the candidate Tickets: Ticket files under `docs/tasks/` whose `Status` is `in-progress`, and Ticket files in the diff.

Done when the changed files and the candidate Tickets are known.

### 2. Tickets

Ask the user which Tickets this commit finishes, as a multiple-choice question: one option per candidate Ticket, the `in-progress` ones first and marked as recommended, plus "Tidak ada".

For each Ticket named, set its `Status` to `review` in the Ticket file and its `Status` cell in `docs/tasks.md`, in the same edit. A Ticket already `review` stays. A Ticket that is `done` is not changed back: tell the user and leave it out of the `Tiket:` lines.

Done when every named Ticket is `review` in its file and in `docs/tasks.md`.

### 3. Message

Write the message from the template. Name your own model exactly as your system information gives it; never guess a version. Show the user the message and the list of files to commit, then ask with the options "Commit" and "Ubah"; on "Ubah", take the corrections and ask again, until the user picks "Commit". Leave out any file the user excludes, and warn before including a file that looks like a secret (`.env`, keys, credentials).

Done when the user picks "Commit", and no `{{` remains in the message.

### 4. Commit

Stage the confirmed files by name (`git add -- <files>`), then commit with the confirmed message. Never use `--no-verify`, never amend, never push. If a hook fails, fix the cause, stage again, and make a new commit.

Done when `git status` shows no confirmed file left uncommitted. Report the commit hash and the first line, and how to find the commit later: `git log --grep='Tiket: <ID>'`.
