# {{PROJECT_NAME}} - agent notes

The lane and the code home live in [`docs/README.md`](docs/README.md). Requirements live in [`docs/requirements/REQUIREMENTS.md`](docs/requirements/REQUIREMENTS.md). `/sigma-plan` fills that file. Read it before you add a script.

Ask the question in the chat. Say what this step does before the question. When a line changes, show `We have:` and then `We will write:`. Put the question on the last line. Write the sentence. An id does not stand in for the sentence.

## Lane

A next command is a fenced code block with only the command inside.

`/sigma-init-docs` → `/sigma-plan` → `/sigma-to-spec` → `/sigma-to-tickets` → `/sg-create-ticket` → GitHub → `/sigma-pick-tickets` → `/sigma-build-factory` → `/sigma-merge`

`/sigma-unslop-tickets` also points at `/sg-create-ticket`. It is optional. It is not a required hop between `/sigma-to-tickets` and `/sigma-pick-tickets`.

Five entrances are parallel. Feedback and document repair do not call each other. `/sigma-retro` is optional. Merge does not wait for it.

1. Outside a build, `/sigma-feedback` files a note. It returns a sentence about a built ticket to that worker. When the sentence is outside this run, it warns.
2. The user types `/sigma-unslop-tickets` to repair open tickets. A yes writes through `/sg-create-ticket`. The reply names `/sigma-pick-tickets`.
3. The user types `/sigma-unslop`. That command writes one review and stops.
4. The user types `/sigma-unslop-docs`. That command rewrites one spec from the code and the passing tests. A closed ticket with no code is left out.
5. The user types `/sigma-retro` after a factory or implement run. It lists skill fixes. It writes nothing until one row is picked. Merge does not wait for it.

## Write scope

Write scope lives in the skill pack `AGENTS.md`.

Ask when a file fits no row there. Do not invent a path. Do not create a loose file at `docs/` root, a new top-level doc folder, or a `-vN` filename.

## Code

`scripts/` is the only code home. Each file is an API call named in the ticket. A workbook contents script follows `sg-workbooks`. A data-model script follows `sg-data-models`. When a token is required, follow `sg-api` first.
