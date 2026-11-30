---
name: hk-eli-workstream
description: Do one HK ELI workstream end to end on its own branch, then report and update the shared tracker and memory. Use when a prompt names a "Workstream:" slug.
---

# HK ELI workstream

## Start

1. Read `AGENTS.md`, `docs/project/memory.md` and your row in `docs/project/TASKS.md`. If the row doesn't exist, add it.
2. Create or switch to branch `codex/<slug>`.
3. Set your row to `in progress` with today's date.

## Build

- Stay inside the folders the prompt allows. If you must go outside them, say why in the report.
- Follow the hard rules and quality bar in `AGENTS.md`. UI work needs every state (empty, loading, error, success) and screenshots.
- Tests: write or update tests with the change. While fixing, re-run only what failed; run the full suite for the folder once at the end.
- If you hit a decision that changes the goal, don't stop: take the recommended option, note the question under "Waiting on the product lead" in `TASKS.md`, and carry on.

## Finish (one batched change)

1. Update your `TASKS.md` row: status, PR, waiting on, next step.
2. Add dated lasting facts to `docs/project/memory.md`; remove any that turned out wrong.
3. Run `$hk-eli-status` to self-check the public-repo rules.
4. Commit, push and open a **draft** PR to `main`: goal-first title, what changed, how it was checked (commands and results), screenshots, gaps.
5. Reply in this order, under 120 words: outcome, PR link, what it depends on, one next step.
