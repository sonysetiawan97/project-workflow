---
name: project-setup
description: Scaffold a new project's skeleton (folders, AGENTS.md, CLAUDE.md, glossary.md, docs/project.md with the project ID and participants, .gitignore, the ADR template, the division folders, the built-in project-commit skill, the skills symlinks) and run git init. Run once per project, before project-grilling.
disable-model-invocation: true
---

# Project setup

Scaffold the skeleton every other `project-*` skill assumes, by copying the templates in `templates/`. Each template mirrors its path in the project.

## Language and naming

- Talk to the user in Indonesian. Every file written into the project is in Indonesian.
- File and folder names are lowercase kebab-case, except `AGENTS.md`, `CLAUDE.md`, `SKILL.md`, `README.md`, `LICENSE`.

## Skeleton

| Project path | Source |
|---|---|
| `AGENTS.md` | `templates/AGENTS.md` |
| `CLAUDE.md` | `templates/CLAUDE.md` |
| `glossary.md` | `templates/glossary.md` |
| `docs/project.md` | `templates/docs/project.md` |
| `architectures/adr/README.md` | `templates/architectures/adr/README.md` |
| `docs/tasks/<division>/.gitkeep` | empty, one per division |
| `skills/README.md` | `templates/skills/README.md` |
| `skills/project-commit/` | `templates/skills/project-commit/`, the whole folder |
| `contracts/.gitkeep` | empty |
| `apps/.gitkeep` | empty |
| `.gitignore` | `templates/.gitignore` |
| `.claude/skills` | symlink to `../skills` |
| `.agents/skills` | symlink to `../skills` |

Create only these paths. `docs/prd.md`, `docs/fsd.md`, `architectures/*.md`, `contracts/*`, `docs/tasks.md` and the Tickets in `docs/tasks/<division>/` belong to their owner skills: each downstream skill checks that its upstream artifact exists, so an absent file is the honest signal that the step has not run.

The two shared templates (`glossary.md`, `architectures/adr/README.md`) are the single source of truth for those formats inside the project. Every other skill reads them from the project.

`skills/project-commit/` is a built-in Project skill: it lives only in the project, not as a global skill, so the team runs it as `/project-commit` and may adapt it per project. Copy it as it is: its `{{...}}` are placeholders of its commit template, not setup tokens.

## Process

### 1. Explore

The target is the current working directory unless the user names another. For every path in the skeleton except the division `.gitkeep` files, record one state: absent, present, or (for the symlinks) a real directory or a symlink to another target. Divisions are chosen in step 2, so list the folders already under `docs/tasks/` instead. A present `docs/project.md` means a re-run: read its name, description and `Peserta`. Also record the git state with `git rev-parse --show-toplevel`: no repo, the target is the repo root, or the target sits inside a parent repo.

Done when every skeleton path except the division `.gitkeep` files has a state, and the existing `docs/tasks/` folders are listed.

### 2. Ask

In Indonesian, one question at a time:

1. Project name. Recommend the folder name.
2. Project description, 1-2 sentences. An open question with no recommended answer: only the user knows the project.
3. Participants: the PM gives their emails in one line, comma-separated, e.g. `example.1@mail.com, example.2@mail.com`. At least one. Each needs a local part, `@` and a domain with a dot; ask again for any that does not. A repeated email is kept once. Role and Divisi are not asked.
4. Divisions. Recommend the folders already under `docs/tasks/` if there are any, otherwise the default `dev`, `qc`, `ui-ux`; the user may add more. Slugs are lowercase kebab-case.

On a re-run (`docs/project.md` present), skip questions 1-3: take the name and description from `docs/project.md`, and ask only whether `Peserta` changes (emails to add or remove), with no change as the recommended answer.

### 3. Confirm

Record the state of each chosen division's `docs/tasks/<division>/.gitkeep`. Show the user three lists: paths to create, paths already present (kept as they are), and conflicts, plus any `Peserta` changes. State the git action: `git init` (no repo), none (already the repo root), or a question whether to `git init` a nested repo (inside a parent repo). Wait for an explicit yes.

### 4. Write

- Write only to absent paths. Existing files stay byte-for-byte as they are.
- Git: run `git init` in the target if it has no repo, or if the user agreed to a nested one. Leave staging and the first commit to the user.
- Copy each template, then replace the setup tokens:
  - `{{PROJECT_NAME}}`: the project name.
  - `{{PROJECT_DESCRIPTION}}`: the description.
  - `{{PROJECT_ID}}`: a new UUID v4 from `python3 -c 'import uuid; print(uuid.uuid4())'`, created once.
  - `{{PARTICIPANT_EMAIL}}`: the template's `Peserta` row repeats once per email, in the order given, with `Role` and `Divisi` empty.
- Existing `docs/project.md`: the one exception to writing only absent paths. Apply the confirmed `Peserta` changes: add a row per new email with empty `Role` and `Divisi`, remove the rows of removed emails, and keep every other row and every other line as it is. `ID Project` never changes.
- Keep every other `{{...}}`. Those are authoring placeholders inside the shared templates, filled later by the skill that writes each artifact.
- Symlinks: `mkdir -p .claude .agents`, then `ln -s ../skills .claude/skills` and `ln -s ../skills .agents/skills`.
- Existing `AGENTS.md` or `CLAUDE.md`: list the template sections it lacks and ask whether to add them.
- Existing `.gitignore`: list the template lines it lacks and ask whether to append them. `apps/*` and `!apps/.gitkeep` matter most: each app under `apps/` has its own repo.
- A conflict (a real `skills` directory under `.claude/` or `.agents/`, or a symlink pointing elsewhere): leave it, report it, ask the user how to resolve it.

### 5. Verify

- `readlink .claude/skills .agents/skills` both print `../skills`.
- `test -f skills/project-commit/SKILL.md && test -f skills/project-commit/templates/commit-message.txt` succeeds.
- `grep -rnE '\{\{[A-Z_]+\}\}' AGENTS.md glossary.md docs/project.md architectures/` prints nothing.
- `grep -E '^- \*\*ID Project:\*\* [0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$' docs/project.md` prints one line.
- `grep -xF 'apps/*' .gitignore` and `grep -xF '!apps/.gitkeep' .gitignore` each print one line.
- If `git init` ran or the target was already the repo root, `git rev-parse --show-toplevel` prints the target.

Done when every check passes. Report what was created, kept and skipped, and name the next step: `project-grilling`.
