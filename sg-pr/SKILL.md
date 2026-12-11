---
name: sg-pr
description: "/sg-pr: Formats a Sigma PR body and opens or updates the GitHub pull request via `gh pr`."
user-invocable: false
---

# /sg-pr

Source: Adapted from mattpocock/skills (MIT).

Format the PR body using the template and section guidance below, then open or update the GitHub pull request via `gh pr` (see **Opening or updating the PR**).

Use this template for writing the PR body:

```markdown
## Summary

<diagram, diff-sketch, or tree>

## Evidence

- **Before:** <screenshot/output/failing test run>
  **After:** <screenshot/output/passing test run>

## Merge Danger

**Door:** <one-way or two-way>

<optional: description>

**Blast Radius:** <one-word description>

<optional: potential ramifications of merge>
```

## Sections

Skip all preambles and keep prose brief. Use the user's domain language from `GLOSSARY.md`.

### Summary

Pick the smallest view that makes the key point clear.

- Show logic or an algorithm as pseudocode:

```text
on(save)
  if content is unchanged
    return cached result
  write new content
  return fresh result
```

- Show runtime control flow as a call tree:

```text
submitForm
  createSession
    persistPrompt
    launchAgent
  navigateToSession
```

- Show UI structure as a component tree, including state and module boundaries that matter:

```text
<SessionPage> (apps/example/src/routes/session.tsx)
  useSessionEvents()
  <SessionToolbar>
    <RunSkillButton> (packages/ui)
```

- Show file responsibility or a broad refactor as a shallow file tree:

```text
src/
├── commands/       # parses user actions
├── sessions/       # owns session state
└── transport/      # sends API requests
```

For Sigma repos, show a shallow directory/element tree across data models and workbook pages:

```text
data-models/
└── revenue-core/
    └── spec.json          # governed Orders source + Net ARR metric
workbooks/
└── arr-review/
    └── pages/
        ├── overview/      # KPI cards + regional trend chart
        └── adjustments/   # Region control + linked input table
```

- Show component interaction, control flow, or data flow with Mermaid:

```mermaid
sequenceDiagram
    participant User
    participant UI
    participant Daemon
    User->>UI: choose command
    UI->>Daemon: send expanded prompt
    Daemon-->>UI: stream result
```

For Sigma lineage (data model to workbook) or control-to-action flows, use Mermaid:

```mermaid
flowchart LR
    Orders[(Warehouse: ORDERS)] --> DM[data-models/revenue-core]
    DM -->|Net ARR metric| Overview[arr-review / Overview KPIs]
    DM -->|Base grain| Adj[arr-review / Adjustments Input Table]
```

```mermaid
sequenceDiagram
    participant User
    participant Control as Region Control
    participant Action as Apply Override
    participant InputTable as Adjustments Input Table
    User->>Control: select EMEA
    Control->>Action: filter & enable submit
    Action->>InputTable: insert override row
    InputTable-->>User: recalculate Net ARR KPI
```

- Use `diff` when the point is what changes and the surrounding shape already exists. Match the diff shape to the topic.

For a component change:

```diff
 <SessionPage>
   useSessionEvents()
   <SessionToolbar>
+    <RunSkillButton />
   <SessionTimeline>
+    <SkillResultCard />
```

For a Sigma workbook or data-model change:

```diff
 workbooks/arr-review/pages/
 ├── overview/
 │   ├── kpi-net-arr.yaml
+│   └── control-region.yaml      # scopes Overview + Adjustments
 └── adjustments/
+    └── input-overrides.yaml     # linked by account_id
```

For a file-layout change:

```diff
 src/
 ├── commands/
+│   └── show-me.ts       # expands the slash command
 ├── sessions/
-└── transport.ts
+└── transport/
+    ├── client.ts
+    └── stream.ts
```

For a call-tree or call-stack change:

```diff
 submitForm
   createSession
     persistPrompt
+    expandSkillMention
     launchAgent
-  navigateToSession
+  navigateToSession
+    subscribeToEvents
```

For a state or control-flow change:

```diff
 on(save)
-  write content
+  if content is unchanged
+    return cached result
+  write new content
+  invalidate cache
```

- Show the whole block when most of it is new, when omitted context would hide ownership or order, or when the user needs a copyable target shape:

```ts
function expandSkill(command: string): string {
  const skillName = command.slice(1);
  return `use the ${skillName} skill`;
}
```

#### Guidance

Place each visual next to the short text it supports. Keep only the calls, files, props, states, and boundaries needed to answer the user's current question or the options to resolve the current discussion point.

You may use one of these, you may use several, it is unlikely you will use all of them. Use your judgement and don't overwhelm the user.

### Evidence

Concrete evidence that the change works. Show a before and after.

- **S-tier (visual):** Before/after screenshots when the change is visual. For Sigma workbooks, include `wb-rep.rb render` PNGs for static pages and charts, or full-refresh browser screenshots of the latest published workbook for interactive controls, modals, and writeback — plus the published workbook permalink(s).
- **A-tier (execution):** Excerpts of `validate-spec.sh`, `wb-rep.rb lint`, `wb-rep.rb verify`, `verify-workbook.sh <workbook-id>`, `GET /v2/dataModels/{id}/spec` read-back, or export/oracle script output (as well as test runs or console output) showing failing -> passing behavior. Name the exact check or assertion that failed before and passes after.

### Merge Danger

Describe whether it's a one-way or two-way door. You can walk back through two-way doors, but not one-way doors. A PR that is cheap to roll back is lower risk. Changes that involve destructive actions or hard-to-reverse decisions are one-way doors — for example, overwriting a published workbook in place, altering an input-table schema or key with live user rows, or renaming/removing a published data model metric or column (versus adding a draft or new page, which is typically two-way).

The blast radius is the potential impact or scope of the changes introduced by this PR. Consider all possibilities, including general regressions (layout shift, consumer breakages, responsiveness) and Sigma-specific signals:

- **Shared data model changes:** metric, formula, relationship, or column-level security edits affecting downstream workbooks and scheduled exports.
- **Input-table schema changes:** column, key, or writeback-action edits affecting live user-entered rows or downstream joins.
- **Publish scope:** overwriting a published workbook vs. editing a draft or adding a new isolated page.
- **Control and grain shifts:** filter, control, or join-grain changes altering KPI totals or row counts across linked elements.

## Opening or updating the PR

After formatting the PR body with the template above, open or update the pull request via `gh pr`:

1. **Confirm the head branch is pushed:** Check the current branch (`git rev-parse --abbrev-ref HEAD`). Never push `main` or `master`. Push the feature branch with `git push -u origin HEAD` if it is not yet published or has unpushed commits.
2. **Check for an existing open PR:** Run `gh pr list --head <branch> --state open --json number,url,isDraft` to see whether an open PR already exists for the head branch.
3. **Write the formatted body to a temporary file:** Save the rendered PR markdown to a temp file (e.g. `mktemp /tmp/sg-pr-body.XXXXXX.md`) and pass it via `--body-file` so special characters, backticks, and fenced code blocks stay intact.
4. **Create a new PR when none exists:** Run:
   ```bash
   gh pr create --base <default> --head <branch> --title "<title>" --body-file <file>
   ```
   Add `--draft` only when the caller explicitly asks for a draft PR.
5. **Update an existing open PR:** Run:
   ```bash
   gh pr edit <number> --body-file <file>
   ```
   When the caller asks to mark an existing draft PR ready for review, also run `gh pr ready <number>`.
6. **Return the PR number and URL:** Report the exact PR number and URL to the caller (and remove the temp body file). Do **not** merge the PR — merging is handled by `/sigma-merge-and-clean`.
