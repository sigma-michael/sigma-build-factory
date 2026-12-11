# sigma-build-factory

A 27-skill agent pack for building Sigma workbooks and data models as code representations (`workbooks/` YAML element-rep, `data-models/` JSON specs, optional `scripts/`) from discovery and requirements through to a merged pull request. Claude Code, Cursor, Codex, and any other agent that reads a `SKILL.md` folder can run them.

User-invoked commands use the `sigma-` prefix plus `wayfinder` (14 skills). System and model-invoked skills use the `sg-` prefix (13 skills).

Free to use under the [MIT license](LICENSE).

## Install

Clone the pack once, then symlink every skill directory into the skills folder your agent reads. Run the loop once for each agent you use.

| Agent | Set `SKILLS_DIR` to |
|---|---|
| Claude Code | `$HOME/.claude/skills` |
| Cursor | `$HOME/.cursor/skills` |
| Codex | `$HOME/.codex/skills` |
| Another agent that follows the shared layout | `$HOME/.agents/skills` |

```bash
git clone https://github.com/sigma-michael/sigma-build-factory.git "$HOME/sigma-build-factory"
export SKILLS_DIR="$HOME/.claude/skills"   # change this row to match the table
mkdir -p "$SKILLS_DIR"
for dir in "$HOME/sigma-build-factory"/*/; do
  [ -f "$dir/SKILL.md" ] || continue
  ln -sfn "${dir%/}" "$SKILLS_DIR/$(basename "$dir")"
done
```

Start a new session so the agent reloads skills. In Claude Code or Cursor, type the command, for example `/sigma-plan`. In an agent without slash commands, name the skill and ask it to follow its `SKILL.md`.

To share the pack with a project instead of your user account, point the same loop at `.claude/skills`, `.cursor/skills`, or `.agents/skills` inside that repo.

The steps in each `SKILL.md` are the contract. Frontmatter keys such as `disable-model-invocation`, `user-invocable`, and `allowed-tools` are hints for agents that understand them. An agent that ignores those keys still follows the steps. When a step says to hand an issue body or repair to `/sg-create-ticket`, follow that skill rather than running `gh issue` directly.

## Workflow

Start once on a new work repo with `/sigma-init-docs`, then move through `/sigma-plan` (or `/wayfinder` for multi-session planning), `/sigma-to-spec`, `/sigma-to-tickets`, `/sg-create-ticket`, GitHub, `/sigma-pick-tickets`, `/sigma-implement` or `/sigma-build-factory`, and `/sigma-merge-and-clean`.

- `/sigma-feedback` runs only at the end of `/sigma-implement` or `/sigma-build-factory` — returning in-scope notes to the build worker and filing out-of-scope notes through `/sg-create-ticket` for `/sigma-plan`.
- `/sigma-unslop`, `/sigma-unslop-tickets`, `/sigma-unslop-docs`, and `/sigma-retro` are standalone review, cleanup, and improvement lanes. They do not block `/sigma-merge-and-clean`.

```mermaid
flowchart TD
  init["/sigma-init-docs"] --> plan["/sigma-plan"]
  init --> way["/wayfinder"]
  way --> plan
  plan --> spec["/sigma-to-spec"]
  spec --> file["/sg-create-ticket"]
  spec --> tickets["/sigma-to-tickets"]
  tickets --> file
  unslopTickets["/sigma-unslop-tickets"] --> file
  unslopDocs["/sigma-unslop-docs"] --> file
  file --> gh["GitHub Issues"]
  gh --> pick["/sigma-pick-tickets"]
  pick --> impl["/sigma-implement"]
  pick --> factory["/sigma-build-factory"]
  impl --> fb["/sigma-feedback (optional)"]
  factory --> fb
  fb --> impl
  fb --> file
  impl --> merge["/sigma-merge-and-clean"]
  factory --> merge
```

## Skills (27)

### User-invoked skills (14)

| Command | What it does | Next / handoff |
|---|---|---|
| `/sigma-init-docs` | Scaffolds the Sigma work repo (`workbooks/`, `data-models/`, `scripts/`, `docs/`, `AGENTS.md`, `.gitignore`), initializes git, and pushes a private GitHub repo. | `/sigma-plan` |
| `/sigma-plan` | Runs `/sg-grilling` and `/sg-domain-modeling` to sharpen product decisions and update `docs/requirements/REQUIREMENTS.md`, `GLOSSARY.md`, and `docs/adr/`. | `/sigma-to-spec` |
| `/wayfinder` | Charts large multi-session work as a shared map of decision tickets on the issue tracker and resolves decisions one at a time until the route is clear. | `/sigma-plan` or `/sigma-to-spec` |
| `/sigma-to-spec` | Synthesizes the current conversation and agreed seams into a `SPEC` issue and publishes it through `/sg-create-ticket`. | `/sigma-to-tickets` |
| `/sigma-to-tickets` | Breaks a spec into vertical-slice tickets, runs parallel sub-agent Blast Radius Reviews over full workbook, data-model, and ticket files before user approval, and publishes through `/sg-create-ticket`. | `/sigma-pick-tickets` |
| `/sigma-pick-tickets` | Loads open tickets via `/sg-create-ticket`, matches them against your criteria with one sub-agent per ticket, and fences the next build command. | `/sigma-implement` or `/sigma-build-factory` |
| `/sigma-implement` | Builds one ticket in `.worktrees/implement-ticket-<N>` using `/sg-api`, `/sg-tdd`, `/sg-review`, and `/sg-pr`, then waits for feedback or merge. | `/sigma-feedback` or `/sigma-merge-and-clean` |
| `/sigma-build-factory` | Builds a spec or ticket set onto a `factory/<slug>` integration branch (`.worktrees/factory-<slug>`) with parallel implementers, serialized live Sigma publishes per workbook/data-model ID, `/sg-review`, and `/sg-pr`. | `/sigma-feedback` or `/sigma-merge-and-clean` |
| `/sigma-feedback` | Runs only at the end of `/sigma-implement` or `/sigma-build-factory`. Routes in-scope notes back to `/sigma-implement` and files out-of-scope notes via `/sg-create-ticket` for `/sigma-plan`. Stops without filing if typed standalone. | `/sigma-implement`, `/sigma-plan`, or stop |
| `/sigma-merge-and-clean` | Strictly PR-scoped and parallel-safe merge and cleanup (replaced `sigma-merge`): merges only named PRs, fast-forwards `main`, and removes only the merged PR's worktree and branch without touching sibling worktrees or other open PRs. | lane ends |
| `/sigma-retro` | Reviews a coding session and proposes improvements tagged `work-repo` or `sigma-build-factory`. | stop |
| `/sigma-unslop` | Scans `workbooks/`, `data-models/`, and `scripts/` for deepening opportunities and writes a visual HTML report to `$TMPDIR` (never inside the repo). | chosen refactor |
| `/sigma-unslop-tickets` | Audits open tickets against repo specs (`keep`, `aggregate-with`, `split`), applies approved edits/closes via `/sg-create-ticket`, and hands splits to `/sigma-to-tickets`. | `/sigma-to-tickets` or `/sigma-pick-tickets` |
| `/sigma-unslop-docs` | Verifies closed tickets against `workbooks/`, `data-models/`, `scripts/`, and tests, then rewrites the spec body through `/sg-create-ticket` so the spec matches the code. | stop |

### System and model-invoked skills (13)

| Skill | Role |
|---|---|
| `/sg-api` | Authenticates to the Sigma REST API (OAuth client credentials or browser PKCE) and exports `SIGMA_BASE_URL` and `SIGMA_API_TOKEN`. Prerequisite for live Sigma calls. |
| `/sg-workbooks` | Authoring, validation, and lifecycle guidance for Sigma workbook specs (`workbooks/<slug>/` YAML element-rep via `wb-rep.rb` and REST `/v2/workbooks`). |
| `/sg-data-models` | Round-trip authoring and verification for Sigma data-model specs (`data-models/<slug>/spec.json` via `curl` and `/v2/dataModels/.../spec`). |
| `/sg-create-ticket` | Sole `gh issue` gateway for creating, viewing, listing, editing, commenting on, closing, and reopening GitHub specs and tickets. |
| `/sg-grilling` | Relentless design-tree interview in rounds to resolve open product and architecture decisions. |
| `/sg-domain-modeling` | Active domain vocabulary and decision capture in `GLOSSARY.md` and `docs/adr/`. |
| `/sg-research` | Multi-turn interactive research against primary sources inside `.worktrees/research/<slug>`; stays alive across follow-up turns and cleans up on `done`. |
| `/sg-prototype` | Multi-turn throwaway prototype inside `.worktrees/prototype/<slug>` to answer one uncertain design question; stays alive across turns and cleans up on `done`. |
| `/sg-codebase-design` | Shared deep-module vocabulary (`module`, `interface`, `depth`, `seam`, `adapter`, `leverage`, `locality`) used by `/sg-tdd` and `/sigma-unslop`. |
| `/sg-tdd` | Seam-first red → green vertical-slice implementation using the 3-tier Sigma verification ladder; never mocks Sigma APIs. |
| `/sg-diagnosing-bugs` | Tight feedback-loop diagnosis workflow for hard bugs and regressions with mandatory secret redaction. |
| `/sg-review` | Parallel 3-axis read-only review (`Standards`, `Spec`, `Verification` with `wb-rep.rb render` PNGs and full-refresh latest-published browser screenshots); uses `.worktrees/review/<slug>` for non-active branches or PRs. |
| `/sg-pr` | Formats the Sigma PR body (`Summary`, `Evidence`, `Merge Danger`) and runs `gh pr create` / `gh pr edit` / `gh pr ready` (never merges). |

## Key contracts

- **Single issue gateway:** `/sg-create-ticket` is the sole `gh issue` gateway for specs (`/sigma-to-spec`), tickets (`/sigma-to-tickets`, `/sigma-feedback`), and repairs (`/sigma-unslop-tickets`, `/sigma-unslop-docs`), as well as read-only ticket listing (`/sigma-pick-tickets`).
- **Full-file Blast Radius Review:** `/sigma-to-tickets` runs parallel read-only sub-agents over full `workbooks/`, `data-models/`, `scripts/`, and ticket files before presenting candidate slices for user approval.
- **3-tier Sigma verification ladder (no API mocking):** `/sg-tdd` climbs from Tier 1 (`validate-spec.sh`, `wb-rep.rb lint`) to Tier 2 (`wb-rep.rb verify`, `verify-workbook.sh`, `GET /v2/dataModels/{id}/spec`) to Tier 3 (`export`/`download` data oracles) and never mocks Sigma APIs.
- **3-axis read-only review:** `/sg-review` runs `Standards`, `Spec`, and `Verification` (including `wb-rep.rb render` PNGs and full-refresh browser screenshots of the latest published workbook) in parallel fresh sub-agents without editing code or mutating Sigma, using `.worktrees/review/<slug>` when reviewing another branch or PR.
- **PR creation vs. merge:** `/sg-pr` formats the PR body and runs `gh pr create`, `gh pr edit`, or `gh pr ready`, and never merges. `/sigma-merge-and-clean` is strictly PR-scoped and parallel-safe, merging only explicitly named PR numbers.
- **End-of-build feedback:** `/sigma-feedback` runs only at the end of `/sigma-implement` or `/sigma-build-factory`.
- **Temp-dir visual reports:** `/sigma-unslop` writes visual HTML reports to `$TMPDIR` rather than committing files under `docs/reviews/`.

## Work repo layout

The work repo is the Sigma project you are building. This pack does not hold project specs, models, or scripts.

| Path | Purpose | Written by |
|---|---|---|
| `AGENTS.md`, `docs/README.md`, `.gitignore` | Repo instructions, docs index, ignores (including `.worktrees/`) | `/sigma-init-docs` |
| `docs/requirements/REQUIREMENTS.md` | Product decisions and requirements | `/sigma-plan` (scaffolded by `/sigma-init-docs`) |
| `GLOSSARY.md`, `docs/adr/` | Canonical domain vocabulary and architecture decision records | `/sg-domain-modeling` (via `/sigma-plan`) |
| `workbooks/<slug>/` | Element-level YAML workbook representations managed via `wb-rep.rb` | `/sg-tdd` via `/sg-workbooks` |
| `data-models/<slug>/spec.json` | Sigma data-model JSON specs managed via `curl` | `/sg-tdd` via `/sg-data-models` |
| `scripts/` | Optional helper, seed, or data-oracle scripts | `/sg-tdd` |
| `$TMPDIR/architecture-review-<timestamp>.html` | Visual deepening report (outside the repo) | `/sigma-unslop` |
| GitHub issues | Specs, epics, and tickets | `/sg-create-ticket` |

If a file fits none of these paths, the agent asks rather than inventing a new document location.

## Standard `.worktrees/` layout

All worktrees live under the gitignored `.worktrees/` directory so parallel sessions never disturb the primary checkout:

| Path | Skill | Lifecycle |
|---|---|---|
| `.worktrees/research/<slug>` | `/sg-research` | Multi-turn; commits findings and cleans up on `done` |
| `.worktrees/prototype/<slug>` | `/sg-prototype` | Multi-turn; commits notes and cleans up on `done` |
| `.worktrees/review/<slug>` | `/sg-review` | Detached read-only checkout for another branch/PR; removed after report |
| `.worktrees/implement-ticket-<N>` | `/sigma-implement` | Single-ticket build; cleaned up by `/sigma-merge-and-clean` |
| `.worktrees/factory-<slug>` | `/sigma-build-factory` | Multi-ticket integration build; cleaned up by `/sigma-merge-and-clean` |

## License

[MIT](LICENSE). Copyright (c) 2026 Michael Khmelik. You can use, copy, and change this pack, including in commercial work. Keep the copyright notice with your copy.
