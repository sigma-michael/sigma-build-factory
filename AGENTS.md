# Edit this pack

Edit this repo when changing any skill folder in `sigma-build-factory`. The product is the 27 skill folders; each folder holds one `SKILL.md` (plus optional reference files or templates).

Write the action, stop condition, and next handoff inside each skill's `SKILL.md`. Do not add machine-specific paths. `README.md` stays the public install and workflow guide for every agent.

## Files you can add

Edit `README.md`, `AGENTS.md`, and each skill's `SKILL.md` or supporting reference/template files. Do not add docs outside those paths. Ask before creating a new skill folder.

### Skill inventory (27)

- **User-invoked (`sigma-*` + `wayfinder`, 14):** `sigma-init-docs`, `sigma-plan`, `wayfinder`, `sigma-to-spec`, `sigma-to-tickets`, `sigma-pick-tickets`, `sigma-implement`, `sigma-build-factory`, `sigma-feedback`, `sigma-merge-and-clean` (replaced `sigma-merge`), `sigma-retro`, `sigma-unslop`, `sigma-unslop-tickets`, `sigma-unslop-docs`.
- **System/model-invoked (`sg-*`, 13):** `sg-api`, `sg-workbooks`, `sg-data-models`, `sg-create-ticket`, `sg-grilling`, `sg-domain-modeling`, `sg-research`, `sg-prototype`, `sg-codebase-design`, `sg-tdd`, `sg-diagnosing-bugs`, `sg-review`, `sg-pr`.

Workbook YAML specs follow `sg-workbooks` (`wb-rep.rb`). Data-model JSON specs follow `sg-data-models` (`curl` against `/v2/dataModels/.../spec`). Any live Sigma call authenticates via `sg-api` first. Never invent Sigma request shapes.

## Lane and key contracts

Main lane:

`/sigma-init-docs` → `/sigma-plan` (or `/wayfinder`) → `/sigma-to-spec` → `/sigma-to-tickets` → `/sg-create-ticket` → GitHub → `/sigma-pick-tickets` → `/sigma-implement` or `/sigma-build-factory` → `/sigma-feedback` (optional at end of build) → `/sigma-merge-and-clean`

Maintenance and analysis lanes (do not block merge): `/sigma-unslop`, `/sigma-unslop-tickets`, `/sigma-unslop-docs`, `/sigma-retro`.

Preserve these contracts across skill edits:

- **`/sg-create-ticket`** is the sole `gh issue` gateway for specs (`/sigma-to-spec`), tickets (`/sigma-to-tickets`, `/sigma-feedback`), repairs (`/sigma-unslop-tickets`, `/sigma-unslop-docs`), merged-PR closes (`/sigma-merge-and-clean`), read-only ticket lists (`/sigma-pick-tickets`), and `sg-tdd` comments. Closed tickets that were not delivered are reopened rather than duplicated.
- **`/sigma-to-tickets`** runs parallel read-only sub-agent Blast Radius Reviews over full workbook, data-model, `scripts/`, and ticket files before user approval.
- **`/sg-tdd`** uses the 3-tier Sigma verification ladder (`validate-spec.sh` / `wb-rep.rb lint` → `wb-rep.rb verify` / `verify-workbook.sh` / `GET /v2/dataModels/{id}/spec` → `export`/`download` data oracles) and never mocks Sigma APIs.
- **`/sg-review`** runs 3 parallel read-only axes (`Standards`, `Spec`, `Verification` with `wb-rep.rb render` PNGs + full-refresh latest-published browser screenshots), never edits code or mutates Sigma, and uses `.worktrees/review/<slug>` when reviewing another branch or PR.
- **`/sg-pr`** formats the Sigma PR body (`Summary`, `Evidence`, `Merge Danger`) and runs `gh pr create` / `gh pr edit` / `gh pr ready`. It never merges.
- **`/sigma-feedback`** runs only at the end of `/sigma-implement` or `/sigma-build-factory` (routing in-scope notes back to `/sigma-implement` and filing out-of-scope notes via `/sg-create-ticket` for `/sigma-plan`). Invoked standalone with no build handoff, it stops and does not file.
- **`/sigma-merge-and-clean`** is strictly PR-scoped and parallel-safe: merges only named PR numbers, fast-forwards `main`, removes only the merged PR's worktree/branch without disturbing sibling worktrees or other open PRs, and closes the ticket parsed from `agent/<N>-` via `/sg-create-ticket` on both fresh and already-merged runs.
- **`/sigma-unslop`** writes visual HTML reports to `$TMPDIR` (never `docs/reviews/`).
- **`/sg-research` and `/sg-prototype`** are multi-turn sessions in isolated worktrees that stay alive across follow-up turns and clean up only on `done` (or `done --discard`).

## Work repo write-scope

`sigma-init-docs` scaffolds the Sigma code-representation work repo. Skills in this pack write only the paths below:

| Path | Skill |
|---|---|
| `AGENTS.md`, `docs/README.md`, `.gitignore` | `sigma-init-docs` |
| `docs/requirements/REQUIREMENTS.md` | `sigma-plan` (scaffolded by `sigma-init-docs`) |
| `GLOSSARY.md`, `docs/adr/` | `sg-domain-modeling` (via `sigma-plan`) |
| `workbooks/<slug>/` (YAML element-rep via `wb-rep.rb`) | `sg-tdd` via `sg-workbooks` |
| `data-models/<slug>/spec.json` (JSON spec via `curl`) | `sg-tdd` via `sg-data-models` |
| `scripts/` (optional helper, seed, or oracle scripts) | `sg-tdd` |
| `$TMPDIR/architecture-review-<timestamp>.html` | `sigma-unslop` (outside repo) |
| GitHub issues | `sg-create-ticket` only |

A file that fits no row: ask. Do not invent a new path.

## Standard `.worktrees/` layout (gitignored)

All agent worktrees live under `.worktrees/` so concurrent sessions stay isolated from the primary checkout:

| Path | Skill | Cleanup |
|---|---|---|
| `.worktrees/research/<slug>` | `sg-research` | Multi-turn; cleans up on `done` |
| `.worktrees/prototype/<slug>` | `sg-prototype` | Multi-turn; cleans up on `done` |
| `.worktrees/review/<slug>` | `sg-review` | Removed after report (or on `done` if kept) |
| `.worktrees/implement-ticket-<N>` | `sigma-implement` | PR-scoped cleanup via `sigma-merge-and-clean` |
| `.worktrees/factory-<slug>` | `sigma-build-factory` | PR-scoped cleanup via `sigma-merge-and-clean` |

## Install path

Document install as symlinking or copying every skill folder (`sigma-*`, `sg-*`, `wayfinder`) into the skills directory each agent reads. `README.md` lists Claude Code, Cursor, Codex, and `$HOME/.agents/skills`. Do not document install into `~/.cursor/skills-cursor/`.

## Publish

GitHub: https://github.com/sigma-michael/sigma-build-factory. The `sigma-michael` account uses a separate `gh` config at `~/.config/gh-sigma-michael`. Push with `GH_CONFIG_DIR=~/.config/gh-sigma-michael` so the default `mskhmelik` login is not used.

## Done

A skill edit is done when its `SKILL.md` clearly states its scope, stop conditions, and handoff; `sigma-implement` delegates TDD to `/sg-tdd`, review to `/sg-review`, and PR opening/updating to `/sg-pr`; and any inventory or contract change is reflected in `README.md` and `AGENTS.md`.
