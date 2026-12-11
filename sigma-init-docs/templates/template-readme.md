# {{PROJECT_NAME}} - Work repo

Read this file before you add a file. The layout is closed.

## Lane

`/sigma-init-docs` → `/sigma-plan` → `/sigma-to-spec` → `/sigma-to-tickets` → `/sigma-pick-tickets` → `/sigma-implement` or `/sigma-build-factory` → `/sigma-feedback` → `/sigma-merge-and-clean`

`/sigma-plan` runs `/sg-grilling` + `/sg-domain-modeling` (`GLOSSARY.md`, `docs/adr/`, plus optional `docs/requirements/REQUIREMENTS.md` notes) before `/sigma-to-spec`.

All specs and tickets live on GitHub via `/sg-create-ticket` (not repo markdown issues). `/sigma-unslop-tickets` also writes through `/sg-create-ticket`; it is optional and not a required hop between `/sigma-to-tickets` and `/sigma-pick-tickets`.

Each command stops and names the next command. The step lives in the skill.

`/sigma-feedback` runs ONLY at the end of `/sigma-implement` or `/sigma-build-factory`, when that run hands it the note and the tickets built in that run. Never invoke it standalone: typed alone with no build handoff, it stops and does not file a ticket. An in-scope note about a built ticket returns to that worker through `/sigma-implement` on its existing branch; an out-of-scope note is filed via `/sg-create-ticket` as a new ticket whose body says `Next command: /sigma-plan`. `/sigma-feedback` and `/sigma-unslop-docs` do not call each other. `/sigma-retro` is optional; merge does not wait for it.

Four parallel maintenance entrances exist:

1. The user types `/sigma-unslop-tickets` to repair open tickets. A yes writes through `/sg-create-ticket`. The reply names `/sigma-pick-tickets`.
2. The user types `/sigma-unslop`. That command writes one review and stops.
3. The user types `/sigma-unslop-docs`. That command rewrites one spec from the code and the passing tests. A closed ticket with no code is left out.
4. The user types `/sigma-retro` after a factory or implement run. It lists skill fixes and writes nothing until one row is picked. Merge does not wait for it.

## How a build finishes

`/sigma-implement` matches one ticket. One worker follows `/sg-tdd`, then `/sg-pr`. A second worker follows `/sg-review`.

The primary checkout stays cleanly on `main`/`master`. Isolated worktrees live under `.worktrees/` (gitignored), branched from `origin/<default>` rather than the user's current branch, and fixes stay on that same branch and worktree:

- `.worktrees/research/<slug>` — multi-turn `/sg-research`, cleaned on `done`
- `.worktrees/prototype/<slug>` — multi-turn `/sg-prototype`, cleaned on `done`
- `.worktrees/review/<slug>` — read-only `/sg-review`
- `.worktrees/implement-ticket-<N>` — single-ticket `/sigma-implement`
- `.worktrees/factory-<slug>` — multi-ticket `/sigma-build-factory` integration branch

`/sigma-merge-and-clean` merges named PRs and cleans up strictly those PRs' worktrees and branches while leaving parallel sessions untouched.

1. The review screenshots the live page. A script pass line is not evidence.
2. A standalone pass fences `/sigma-merge-and-clean`. A factory pass does not. That factory branch is the tree.
3. A factory pass merges into the factory branch. A second miss leaves that branch unchanged. Yes, accept, or happy prints `/sigma-merge-and-clean`.
4. The user's sentence replaces the old requirements line. No question about which line wins. A line the user reads starts with that sentence, then the sentence we will write. An issue number stays in the command the user will type.
5. A closed ticket the user says was not delivered is reopened, not duplicated.
6. A second flag of a passed acceptance opens with: `/sg-review and /sigma-implement both passed a page the user still rejects.`
7. Topic pickup reads the Topic line, the parent spec, and the numbered requirements line. The other tickets in the wave still start.

## Repo layout and code representations

This repo holds Sigma YAML/JSON code representations and helper scripts across three directories, published via `/sg-api`, `/sg-workbooks`, and `/sg-data-models`:

- `workbooks/` — element-level YAML workbook specs managed by `/sg-workbooks` (`wb-rep.rb`).
- `data-models/` — JSON data-model specs (`spec.json`) managed by `/sg-data-models`.
- `scripts/` — optional helper, seed, or data-oracle scripts.

When an API token is required, authenticate via `/sg-api` first. `/sg-tdd` commits the files named in the ticket; `/sigma-implement` starts that skill.

Any other code folder has no row in the write-scope table. Ask.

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

The only file at `docs/` root is `docs/README.md`.

## Scaffold

This command writes `AGENTS.md`, `docs/README.md`, `docs/requirements/REQUIREMENTS.md` (headings only; optional notes updated during `/sigma-plan`), and empty-directory markers `workbooks/.gitkeep`, `data-models/.gitkeep`, and `scripts/.gitkeep` when each directory has no files. It writes `.gitignore` (`.DS_Store`, `.worktrees/`, `.env`, and `renders/`) only when that file is missing. It does not create `docs/reviews/` or `GLOSSARY.md`.
