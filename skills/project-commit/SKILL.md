---
name: project-commit
description: Commit the work in the Project repo with a message from the template, carrying the Ticket IDs and the Project ID as git trailers, and move each finished Ticket to review. Run whenever work in the Project repo is ready to commit.
disable-model-invocation: true
---

# Project commit

Commit the changes in the Project repo, never in `apps/<app>/`: each app has its own repo (ADR-0014). The message follows the template, so every commit names the Tickets it finishes and the Project it belongs to, and `git log --grep` finds them later. A commit with no Ticket is allowed, for example after `project-prd`.

## Language

- Talk to the user in Indonesian. The commit message is in Indonesian, except the type (`feat`, `fix`, ...), the trailer keys and the IDs.
- Use the terms in `glossary.md`.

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

The trailer keys are `Tiket` and `ID-Project`, with no space, so `git interpret-trailers --parse` reads them.

## Process

### 1. Check

- The current folder is the Project root: `docs/project.md` exists. If absent, stop and tell the user to run `project-setup`.
- `git status --porcelain` lists changes. If none, stop and say there is nothing to commit.
- Read `docs/project.md`, `glossary.md`, `git status`, and `git diff` plus every untracked file.
- List the candidate Tickets: Ticket files under `docs/tasks/` whose `Status` is `in-progress`, and Ticket files in the diff.

Done when the changed files and the candidate Tickets are known.

### 2. Tickets

Ask the user which Tickets this commit finishes, recommended answer first: the `in-progress` candidates. "None" is a valid answer.

For each Ticket named, set its `Status` to `review` in the Ticket file and its `Status` cell in `docs/tasks.md`, in the same edit. A Ticket already `review` stays. A Ticket that is `done` is not changed back: tell the user and leave it out of the `Tiket:` lines.

Done when every named Ticket is `review` in its file and in `docs/tasks.md`.

### 3. Message

Write the message from the template. Show the user the message and the list of files to commit, then apply corrections until the user confirms both. Leave out any file the user excludes, and warn before including a file that looks like a secret (`.env`, keys, credentials).

Done when the user confirms, and no `{{` remains in the message.

### 4. Commit

Stage the confirmed files by name (`git add -- <files>`), then commit with the confirmed message. Never use `--no-verify`, never amend, never push. If a hook fails, fix the cause, stage again, and make a new commit.

Done when `git status` shows no confirmed file left uncommitted. Report the commit hash and the first line, and how to find the commit later: `git log --grep='Tiket: <ID>'`.
