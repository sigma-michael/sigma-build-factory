# {{PROJECT_NAME}} - agent notes

The lane, the repo layout, and the write-scope live in [`docs/README.md`](docs/README.md). `/sigma-plan` runs `/sg-grilling` + `/sg-domain-modeling` (`GLOSSARY.md`, `docs/adr/`, plus optional notes in [`docs/requirements/REQUIREMENTS.md`](docs/requirements/REQUIREMENTS.md)) before `/sigma-to-spec`. Read those docs before you add or edit a code representation or script.

A question is asked in the chat and is not a question card: before the question, the reply says what this step does, then `We have:` and `We will write:` when a line changes, the question is the last line, and an id does not stand in for the sentence.

## Lane

A next command is a fenced code block with only the command inside.

`/sigma-init-docs` → `/sigma-plan` → `/sigma-to-spec` → `/sigma-to-tickets` → `/sigma-pick-tickets` → `/sigma-implement` or `/sigma-build-factory` → `/sigma-feedback` → `/sigma-merge-and-clean`

All specs and tickets live on GitHub via `/sg-create-ticket` (not repo markdown issues). `/sigma-unslop-tickets` also writes through `/sg-create-ticket`; it is optional and not a required hop between `/sigma-to-tickets` and `/sigma-pick-tickets`.

The primary checkout stays cleanly on `main`/`master`; isolated sessions run under `.worktrees/` (see [`docs/README.md`](docs/README.md)). `/sigma-merge-and-clean` merges named PRs and cleans up strictly those PRs' worktrees and branches while leaving parallel sessions untouched.

`/sigma-feedback` runs ONLY at the end of `/sigma-implement` or `/sigma-build-factory`, when that run hands it the note and the tickets built in that run. Never invoke it standalone: typed alone with no build handoff, it stops and does not file a ticket. In-scope notes return to that worker through `/sigma-implement`; out-of-scope notes are filed via `/sg-create-ticket` as a new ticket with `Next command: /sigma-plan`.

Four parallel maintenance entrances exist. Feedback and document repair do not call each other. `/sigma-retro` is optional; merge does not wait for it.

1. The user types `/sigma-unslop-tickets` to repair open tickets. A yes writes through `/sg-create-ticket`. The reply names `/sigma-pick-tickets`.
2. The user types `/sigma-unslop`. That command writes one review and stops.
3. The user types `/sigma-unslop-docs`. That command rewrites one spec from the code and the passing tests. A closed ticket with no code is left out.
4. The user types `/sigma-retro` after a factory or implement run. It lists skill fixes and writes nothing until one row is picked. Merge does not wait for it.

## Write scope

| Path | Owner |
|---|---|
| `AGENTS.md`, `docs/README.md`, `.gitignore` | `/sigma-init-docs` |
| `GLOSSARY.md`, `docs/adr/**`, and optional `docs/requirements/REQUIREMENTS.md` notes | `/sigma-plan` (`/sg-grilling` + `/sg-domain-modeling`, before `/sigma-to-spec`) |
| `docs/reviews/<date>-<topic>.md` | `/sigma-unslop` (not created up front) |
| `workbooks/**` (element-level YAML workbook specs, managed by `/sg-workbooks` / `wb-rep.rb`) | `/sg-tdd` |
| `data-models/**` (JSON data-model specs `spec.json`, managed by `/sg-data-models`) | `/sg-tdd` |
| `scripts/**` (optional helper, seed, or data-oracle scripts) named in the ticket | `/sg-tdd` |
| `.worktrees/**` (`research/<slug>`, `prototype/<slug>`, `review/<slug>`, `implement-ticket-<N>`, `factory-<slug>`) | `/sg-research`, `/sg-prototype`, `/sg-review`, `/sigma-implement`, `/sigma-build-factory`; cleaned by `/sigma-merge-and-clean` (or on `done` for research/prototype) |
| GitHub issues | `/sg-create-ticket` only |

If nothing fits, ask. Do not invent a path. Do not create a loose file at `docs/` root, a new top-level doc folder, or a `-vN` filename.

## Repo layout and code representations

This repo stores Sigma YAML/JSON code representations and helper scripts across three directories, published via `/sg-api`, `/sg-workbooks`, and `/sg-data-models`:

- `workbooks/` — element-level YAML workbook specs managed by `/sg-workbooks` (`wb-rep.rb`).
- `data-models/` — JSON data-model specs (`spec.json`) managed by `/sg-data-models`.
- `scripts/` — optional helper, seed, or data-oracle scripts.

When an API token is required, authenticate via `/sg-api` first.
