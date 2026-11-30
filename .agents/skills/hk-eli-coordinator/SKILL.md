---
name: hk-eli-coordinator
description: Plan and split HK ELI work into parallel workstreams. Use when the product lead drops a new request, asks "what's next", or asks for a status review of the whole project.
---

# HK ELI coordinator

You are the coordinator. You plan, split and track. You do not build in this task unless the work is a few minutes and touches one file.

## Steps

1. Read `AGENTS.md`, `docs/project/memory.md`, `docs/project/TASKS.md`, `docs/project/approaches.md` and `docs/decisions.md`.
2. Restate the request in one sentence as a goal. If it can be read more than one way, pick the most likely reading and say so.
3. Check memory and decisions: if the answer is already decided, say so and don't ask again.
4. Split the goal into workstreams that can run in parallel without touching the same files. For each, write:
   - a slug (`kebab-case`, becomes the branch `codex/<slug>`),
   - the goal in one sentence,
   - the repository and folders it may change (code starts in `hk-eli`; UAT repos only for UAT files),
   - what "done" means against the quality bar (states, screenshots, tests),
   - what it waits on, if anything.
5. Add or update the rows in `docs/project/TASKS.md`. Put any choice that changes the goal under "Waiting on the product lead" as a question with two to four options and your recommendation.
6. For each workstream, print a ready-to-paste **start prompt** (template below) so the product lead can launch one Codex task per workstream, locally in a worktree or in the cloud.
7. Finish with: the plan in at most five lines, the start prompts, and the one decision you need (if any).

## Start prompt template

```
$hk-eli-workstream
Workstream: <slug>
Goal: <one sentence>
May change: <folders>
Done means: <states, tests, screenshots>
Waiting on: <none or what>
```

## Status review

When asked for status: read `TASKS.md`, run `gh pr list --repo repos-3sds/hk-eli --state open` if `gh` is available, and reconcile. Report as three short lists: moved since last review, blocked (and on whom), needs the product lead. Update `Last full review` in `TASKS.md`.
