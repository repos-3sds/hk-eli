# Running HK ELI in Codex: the coordinator pattern

This is how to get the same project management in OpenAI Codex that the Claude project gives: standing rules, a shared memory, a coordinator that splits work into parallel tasks, status tracking, batched updates and the quality bar.

Checked against the Codex docs on 30 Nov 2026 (the developers.openai.com Codex pages now redirect to learn.chatgpt.com/docs). Menu names change often; if one below has moved, search the app's settings for the same word.

## What maps to what

| In the Claude project | In Codex | Where it lives |
| --- | --- | --- |
| Project instructions (standing rules) | `AGENTS.md`, read automatically at the start of every task. Root first, then the folder you work in (`poc/AGENTS.md`, `web/AGENTS.md`); closer files win | Repo root and folders |
| Project memory | `docs/project/memory.md`, updated by each task in its PR. Codex's own "memories" feature is per machine and off by default, so it can't be the shared memory | Repo |
| Private memory (names, Mac paths, trial site) | `docs/project/private-notes.md`, git-ignored, only on your Mac | Your clone only |
| Coordinator in the project chat | A coordinator task that runs the `$hk-eli-coordinator` skill | `.agents/skills/` |
| Threads | One Codex task (cloud) or thread (app, in its own worktree) per workstream, running the `$hk-eli-workstream` skill | Codex app / Codex Cloud |
| Progress checklist and thread status | Rows in `docs/project/TASKS.md`, updated at start and finish | Repo |
| Batching of updates | Each task updates tracker, memory and PR in one change, and replies in four lines | Rule in `AGENTS.md` |
| Quality bar and self-review | Rules in `AGENTS.md`, the `$hk-eli-status` check, the `hk-eli-reviewer` subagent and "Code Review Rules" for `@codex review` | Repo |
| Scheduled check-ins | Codex automations (scheduled tasks) | Codex app |

The one real gap: Codex has no coordinator that messages running tasks by itself or a shared project chat. You start each task from a prompt the coordinator writes for you, and the tasks talk to each other only through `TASKS.md` and `memory.md` on `main`. That is why every task must merge its tracker update.

## One-time setup (about 20 minutes)

1. **Merge the PR that adds these files** to `main` of `repos-3sds/hk-eli`. Codex reads `AGENTS.md` from the branch it starts on.
2. **Connect GitHub to Codex** (Codex settings, connect your GitHub account) and give it access to `repos-3sds/hk-eli`, `hk-eli-backend` and `hk-eli-frontend` only. The Codex GitHub app is already on `hk-eli` (its bot commented on PR #27); add the other two in the app's repository access.
3. **Create a cloud environment** for `repos-3sds/hk-eli` (Settings, Codex Cloud, Environments):
   - Install script:
     ```bash
     cd poc && python3.12 -m venv .venv && .venv/bin/python -m pip install --require-hashes -r requirements-dev.txt
     cd ../web && npm ci
     ```
   - Internet access: leave public internet off for the agent phase; turn on "package manager domains" only if a task must install something new.
   - No secrets. The repo works with mock Tableau and the model off. Add a Gemini key as a secret only if you want live-model tests, and never for UAT or office values.
   - Publish the environment.
   - Make two more environments, one each for `repos-3sds/hk-eli-backend` (install: `python3.12 -m venv .venv && .venv/bin/python -m pip install --require-hashes -r requirements-dev.txt`) and `repos-3sds/hk-eli-frontend` (install: `npm ci`). Use them only for UAT image and deploy work; code changes start in `hk-eli`. Each of those repos has its own short `AGENTS.md` that points back here.
   - Don't add the colleague repos to Codex. Codex can push to any repo it is given; keeping them out is what keeps them safe. Read them from the local clones on the Mac when you need to compare.
4. **Open the repo in the Codex desktop app** on the Mac (`~/Documents/hk-eli`) as a project, and trust it so `.codex/config.toml` and `.codex/agents/` load.
5. **Create your private notes:** copy the private notes file I gave you into `~/Documents/hk-eli/docs/project/private-notes.md`. It is git-ignored.
6. **Turn on code review** for the repo (Codex settings, Code review: automatic review on PRs). It follows the "Code Review Rules" section of `AGENTS.md`. You can also comment `@codex review` on any PR.
7. Optional: **a daily status automation** in the Codex app: a scheduled task in the hk-eli project, weekdays 9:00, with the prompt "Daily status" below. Its results land in the app's Scheduled inbox.

## The daily loop

1. **New request:** start one task (local or cloud) and paste the coordinator prompt with your request. It reads the rules, memory and tracker, splits the work, updates `TASKS.md` and gives you one start prompt per workstream.
2. **Launch the workstreams:** paste each start prompt into its own task. In the app, choose "new worktree" for each so they don't collide; in the cloud, each task gets its own workspace. Two to four in parallel is a good number.
3. **Leave.** Each task builds on `codex/<slug>`, updates its tracker row and memory, opens a draft PR, and replies in four lines: outcome, link, dependency, next step.
4. **Review:** read the PRs. Ask for `@codex review` if you want a second read. Merge what's good; merging is what publishes the tracker and memory to the next tasks.
5. **Decide:** open `TASKS.md`, section "Waiting on the product lead". Answer in a new coordinator task ("Decision: PR #14 close") and it records the decision in `memory.md` and `docs/decisions.md`.

## Copy-paste prompts

**Coordinator (new request)**
```
$hk-eli-coordinator
Request: <what you want, in your words>
```

**Workstream (the coordinator writes these for you)**
```
$hk-eli-workstream
Workstream: <slug>
Goal: <one sentence>
May change: <folders>
Done means: <states, tests, screenshots>
Waiting on: <none or what>
```

**Daily status (good as an automation)**
```
$hk-eli-coordinator
Status review only. Don't build anything. Reconcile docs/project/TASKS.md with open PRs and give me: moved since last review, blocked and on whom, needs me.
```

**Record a decision**
```
$hk-eli-coordinator
Decision: <the decision>. Record it in docs/decisions.md and docs/project/memory.md, update TASKS.md, and open a draft PR.
```

**Second-opinion review on a branch (local)**
```
Spawn the hk-eli-reviewer agent on branch codex/<slug> and report its findings.
```

## Files this setup adds

| Path | Purpose |
| --- | --- |
| `AGENTS.md` | Standing rules, hard rules, task lifecycle, quality bar, commands, Code Review Rules |
| `poc/AGENTS.md`, `web/AGENTS.md` | Folder-specific rules and commands |
| `docs/project/memory.md` | Shared project memory (public-safe) |
| `docs/project/TASKS.md` | Workstream tracker |
| `docs/project/approaches.md` | All repos and approaches, with status |
| `.agents/skills/hk-eli-coordinator/` | Plan, split, status review |
| `.agents/skills/hk-eli-workstream/` | One workstream end to end |
| `.agents/skills/hk-eli-status/` | Final self-check |
| `.codex/config.toml` | Project settings (subagent limit) |
| `.codex/agents/hk-eli-reviewer.toml`, `hk-eli-explorer.toml` | Custom subagents |

## Limits to know

- `AGENTS.md` files are combined up to 32 KiB by default (`project_doc_max_bytes`). Keep rules short; put detail in `docs/`.
- Cloud tasks run offline after setup unless you enable internet, so they can't reach the Mac, the Tableau trial or Dify. Live tests stay on the Mac.
- Codex reads `AGENTS.md` once per task; restart a running task after changing it.
- Claude Code keeps working from the same files (`CLAUDE.md` imports `AGENTS.md`), so you can switch between the two.
