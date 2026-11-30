# Workstreams

One row per workstream. One Codex task (or thread) works on one workstream at a time. Update your row when you start and when you finish, in the same PR as the work. The coordinator re-reads this file before splitting new work.

Status values: `todo`, `in progress`, `review` (PR open, needs the product lead), `blocked` (waiting on someone), `done`.

Last full review: 30 Nov 2026.

## Open

| Workstream | Status | Branch / PR | Waiting on | Next step |
| --- | --- | --- | --- | --- |
| Digimarkets widget fit: rebuild the widget natively in the Digimarkets framework | blocked (since 25 Nov) | none yet | The Digimarkets team's framework kit (photos of the starter kit or answers to our questions) | When the kit arrives, map Today, Chat and Prompts onto its components and build the Chat flow first |
| Dify migration: Chatflow and Agent apps, Python context, grade and reflect | blocked (since 25 Nov) | draft PR #26 | The product lead's go-ahead for the live long-thread test and the budget for it; bank Dify hosting details (edition, version, owner, model access) | Pull the thread fix onto the Mac test agent, run one 8-turn thread through both apps |
| MariaDB store for the agent | review | PR #14 | Review. Note the UAT store is now Elasticsearch, so this may be superseded | Product lead decides: merge as an option, or close in favour of Elasticsearch |
| First-time-user audit gaps 1 to 10 | review | PR #6 | Product lead: close (suggested, the UI it fixes was set aside) or keep | Close if confirmed |
| Real user questions with expected answers (evaluation set from the office) | todo | none | Office: real questions from launch users | Turn them into evaluation cases in `poc/` |
| Office checks B14 to B16, W8, real-data comparison | todo | none | Office run | Run inside the office; only the differences come back |
| Tableau worksheet asks W1 to W9 | todo | none | Tableau owners | Show the working POC with the asks |
| Java edge (SSO, identity, limits, audit) | todo | none | Bank: Spring Boot version, SSO details | Start once the version is confirmed |
| Sync UAT repos with `hk-eli` main (subtree split of `poc/` and `web/`) and set `hk-eli-backend` default branch to `main` | todo | none | Product lead: the default-branch switch in repo settings | Run the subtree split, open PRs in both UAT repos |
| Elasticsearch store (replaces SQLite/MariaDB in UAT) | todo | none | Bank: Elasticsearch access for the project | Design the index layout for history, feedback and audit |

## Waiting on the product lead

- PR #6: close or keep?
- PR #14: merge as an option or close in favour of Elasticsearch?
- PR #26: go-ahead and budget for the live long-thread test.
- `hk-eli-backend` still has `claude/project-thread-5ywinq` as its default branch (checked 30 Nov). Switch it to `main` in the repo settings.

## Done (most recent first)

| Workstream | Finished | Where |
| --- | --- | --- |
| Functional decks (full, short) and Technology Handover deck | 25 Nov | Project files, not in this repo |
| MVP 1 screens added to Figma | 24 Nov | Redesign Figma file |
| Package frontend and backend for UAT | 24 Nov | PR #25 merged; `hk-eli-backend`, `hk-eli-frontend` |
| What-if scenarios with embedded Tableau views | 23 Nov | PRs #15 to #24 merged |
| Robust intent understanding | 23 Nov | PR #19 merged |
| logical-query-mcp ideas inside the agent | 23 Nov | Merged into `poc/` |
| Python chatbot, office audit and office zip | 19 to 20 Nov | PRs #8 to #11 merged |
| Discovery, business vision, decisions docs | 4 to 11 Nov | `docs/` |
