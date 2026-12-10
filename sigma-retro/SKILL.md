---
name: sigma-retro
description: Use /sigma-retro to conduct a retrospective on a coding session.
user-invocable: true
disable-model-invocation: true
---

# /sigma-retro

Source: Adapted from mattpocock/skills (MIT).

The user has asked for a **retrospective**. You are suggesting improvements to the coding agent's **environment** to improve future runs.

## Steps

1. Call the Skill tool with `writing-for-agents` for the style guide to steering files.

2. Read the primary sources for the session the user specifies. This may mean searching through session logs on this machine. If the user doesn't specify a session, default to the current one.

3. Look for candidates for improvement in these categories.

- **Navigation**: how easy was it for the agent to find the right files? Are there hidden dependencies between files? Would a **navigation pointer** make it easier? _Use when_ the session took a long time to find a piece of information.
- **Automated checks**: are there automated checks that could catch errors the agent made? Spec validation, linting, typing, tests, filesystem linters? Discover and read the repo's own check commands first — Sigma repo checks (`validate-spec.sh`, `wb-rep.rb lint`, `verify-workbook.sh`, `Makefile`, `scripts/`), `package.json`/build-tool `lint`/`check` scripts, and CI workflows — so a check that already exists but sits unwired or silently broken is the finding, not a reinvention. A repo with no **guardrail** (no pre-commit hook and no CI job running its validation/lint/typecheck/test commands) is itself a finding: an un-checked repo is a standing missed opportunity, not a neutral default. _Use when_ the agent made a mistake an automated check could have caught, or the repo has no guardrail at all.
- **Coding standards**: should the **reviewer agent** be given a new rule to enforce? Should an existing rule be removed or clarified? Classify the violation first: a **mechanical** one (a fixed syntactic pattern, a banned API, an import shape, a file-location rule) gets a deterministic check, full stop: a custom rule in the repo's own linter or validation script, a new pre-commit hook, or a new CI job, whichever the repo's language and existing guardrail make cheapest. Default to building the check over writing the rule. Reserve `CODING_STANDARDS.md` for genuine **judgement calls** (cross-file consistency, "matches the surrounding style," anything no guardrail could ever substitute for). _Use when_ the reviewer agent failed to catch a mistake.
- **Global AGENTS.md**: are there any steering instructions that should be moved to coding standards (or automated checks) instead? _Use when_ the AGENTS.md file is particularly large - in the repo OR the user's global scope.
- **Tool economy**: did the agent make expensive tool calls that could be streamlined? Is there any custom tooling (CLI's, MCP's) that is particularly token-inefficient? _Use when_ the agent made an expensive tool call.
- **No-ops**: look for instructions in steering files that don't modify the agent's behavior. _Use when_ the steering files are large and unwieldy.
- **Information access**: look for opportunities to increase the agent's access to information. Teeing dev server logs, readonly access to third-party services. _Use when_ a crucial piece of information was not available to the agent.

4. Tag **every** finding with its target repo so skill-pack improvements are never mistakenly applied to a client work repo (and client-specific conventions never leak into the shared skill pack):
   - **`work-repo`**: client `AGENTS.md`, `CODING_STANDARDS.md`, `GLOSSARY.md`, repo validation scripts (`validate-spec.sh`, `verify-workbook.sh`, `scripts/`), hooks, or CI.
   - **`sigma-build-factory`**: skill-pack rules, review checks, TDD/builder guidance, or shared skill files.

5. Present the tagged candidates to the user, in order of severity.

## Reference

### Implementation vs Review

Remember that all work goes through two stages: implementation and review. The implementation agent has the most **context pressure**. They are responsible for exploration, writing code, and debugging failures.

The review agent has the least context pressure - it receives a diff, so no exploration needed. It often does not need to write code or debug.

This means that the review agent should be responsible for imposing coding standards, not the implementation agent.

### Files

You have access to files across two target repos — keep each change in its matching repo:

- `work-repo` — `CLAUDE.md`/`AGENTS.md`: pushed to the context window of any agent working in the client repo. Use sparingly, usually only for **navigation pointers** to other files.
- `work-repo` — `CODING_STANDARDS.md`: read during review, not implementation. Add **navigation pointers** to docs folders if the standards file gets more than 1,000 lines long.
- `work-repo` — `GLOSSARY.md`, docs, and repo checks (`validate-spec.sh`, `wb-rep.rb lint`, `verify-workbook.sh`, `Makefile`, `scripts/`, CI): canonical domain terms, reference docs pointed to by other files, and deterministic guardrails. Look for existing docs and checks before writing new ones.
- `sigma-build-factory` — Skills: use skills for shared rules, review checks, TDD/builder guidance, docs whose description belongs in the agent's context window, or user-invoked commands. Follow the advice in the `writing-for-agents` skill.
