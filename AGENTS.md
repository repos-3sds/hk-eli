# Working on the HK ELI Chatbot

This file is read by both Codex and Claude Code (`CLAUDE.md` imports it). It holds the standing rules. The living state of the project is in four files under [`docs/project/`](docs/project/):

| File | What it holds | Who updates it |
| --- | --- | --- |
| [docs/project/memory.md](docs/project/memory.md) | Lasting facts and decisions any new task would otherwise have to ask the product lead again | Every task, in the same change, when it learns something lasting |
| [docs/project/TASKS.md](docs/project/TASKS.md) | The workstreams: status, owner task, branch/PR, what each is waiting on | Every task, at start and at finish |
| [docs/project/approaches.md](docs/project/approaches.md) | Every repository (ours and reference-only) and every approach tried, with status: current, superseded, done, blocked | Any task that changes an approach's state |
| [docs/project/codex-guide.md](docs/project/codex-guide.md) | How the product lead runs the coordinator pattern in Codex, with copy-paste prompts | Only when the way of working changes |

If `docs/project/private-notes.md` exists in your checkout, read it too. It is git-ignored and never committed, because this repository is **public**.

Read [docs/README.md](docs/README.md) next. It points to the business vision and objective, the decisions and stakeholder answers, and the discovery (personas, journeys, requirements R1 to R41). Precedence when sources disagree: what the product lead says in the current task, then `docs/decisions.md`, then `docs/project/memory.md`, then the vision, then discovery.

## The short version

- **What it is:** the HK ELI Chatbot, an internal Digimarkets widget for the people who run the Hong Kong ELI business. End user-facing docs with "\*Will be part of Ask-MIRA in future".
- **Objective:** measurable DVC uplift over 2027 to 2029 against the approved business case, from rollover pockets, reactivation and quoted-not-traded, proven by linked conversion against an Oct to Dec 2026 baseline.
- **Launch users (about 70, internal only):** P1 GFM WMS specialist, P2 CBG Product Manager, P3 CBG Treasury Sales Manager. They see all trades and use Tableau today. Not RMs yet.
- **Rules that shape every answer and screen:** figures come from data and the model only words them; two freshness clocks (data as of last night's close, prices as of this morning); insight is not advice; rank inside concentration limits; figures must match Tableau.
- **Look:** dark Digimarkets style. Screens work standalone; widget-linking features stay visible but switched off.
- **Data in this repo is fictional.**

## Architecture: where things stand (30 Nov 2026)

- **On `main` today:** the Python agent in `poc/` answers every question from the 12 HK_ELI Tableau views (code picks the view, filters and figures; Gemini only reads the question and writes the words; every figure is checked against the rows). `web/` is the Angular 21 + Material widget (Today, Chat, Prompts). SQLite is the laptop and trial store. `compose.uat.yaml` runs both as two containers.
- **Direction since 24 Nov 2026 (wins over older docs that say "No Dify"):** move orchestration from the Stork API to **Dify**. Flow: UI sends the question, Java edge, Python assembles the context, Dify processes, fetches through a Python tool and streams, then Python grades the answer against the data (one rewrite, then a safe template). Draft PR #26 holds the Dify Chatflow and Agent apps. The draft answer streams marked "checking figures" and the graded answer replaces it.
- **Bank UAT target stack:** UI as Web Components (Polymer/Lit) built natively inside Digimarkets on OpenShift; backend Java + Spring Boot on OpenShift; AI services Python + Flask on OpenShift; Elasticsearch as the store; enterprise ELK for logs; secrets only from the bank's secrets service (nothing in code or config). Digimarkets accepts only widgets built natively in its own framework, so `web/` (Angular) is the demo and reference, not the shipping widget.
- **UAT repos:** `repos-3sds/hk-eli-backend` (from `poc/`) and `repos-3sds/hk-eli-frontend` (from `web/`), two Docker images, no login for now. Change code here in `hk-eli` first, then bring it across with `git subtree split`; see [approaches.md](docs/project/approaches.md) for which repo to change.

## Hard rules (never break these)

1. **Push only to `repos-3sds/hk-eli`, `repos-3sds/hk-eli-backend` and `repos-3sds/hk-eli-frontend`.** Colleague repos (any other owner's repository; the list is in the private notes) are reference only: read them, never push to them, never depend on their code as-is.
2. **This repo is public.** No people's names, emails, business-case figures, internal deck figures, internal hostnames, credentials, API keys or real client data. Private context goes in the git-ignored `docs/project/private-notes.md`.
3. **Office zips** contain no git history and no git information at all: no `.git*`, no `.github/`, no commit ids, no `ghcr.io` or repository URLs. Leave out `AGENTS.md`, `.agents/` and `.codex/` too. Build from `git archive` into a staging folder, strip those, then run `poc/office/make_clean_zip.py` (it excludes all of these).
4. **Nothing irreversible without the product lead's typed go-ahead in the task:** merges to `main`, production or UAT changes, deleting branches or data, creating API keys, sending anything outside the repo. Opening a branch or a draft PR is fine.
5. **Never skip, disable or weaken a test to get green.**
6. **Don't re-ask anything already decided.** Check `docs/decisions.md` and `docs/project/memory.md` first.

## How a task works (the coordinator pattern)

Work is split into **workstreams** listed in [docs/project/TASKS.md](docs/project/TASKS.md). One Codex task (or thread) works on one workstream. A coordinator task plans and splits; workstream tasks build.

**At the start of every task**

1. Read this file, `docs/project/memory.md` and the workstream's row in `docs/project/TASKS.md`.
2. If the ask can be read more than one way, start on the most likely reading and say which one you chose.
3. Set the workstream's status to `in progress` in `TASKS.md` with today's date.

**While working**

- Branch per workstream: `codex/<workstream-slug>`. Small commits with plain messages.
- Re-run only the tests that failed while fixing; run the whole suite once before handing over.
- Keep the product lead's attention for decisions. If a choice changes the goal, write it as a question with two to four options and a recommendation, keep working on the recommended option, and record it under "Waiting on the product lead" in `TASKS.md`.

**At the end of every task (batch the update into one change)**

1. Update the workstream row in `TASKS.md`: status (`done`, `blocked`, `review`), PR link, what it waits on.
2. Add any lasting fact to `docs/project/memory.md` (dated, one line, in the right section). Remove facts that turned out wrong.
3. Open a draft PR (title says the goal in plain words) with: what changed, how it was checked (commands and results), screenshots for UI work, gaps raised openly.
4. Finish with a short report in this order: outcome, link, what it depends on, the one next step. Under 120 words unless asked.

## Quality bar (the product lead's standing rule)

- Deliver complete flows end to end, not single screens. Every state counts: empty, loading, error and success (and stopped, zero results, over limit where they apply).
- With each delivery, show the flow working with screenshots or a walkthrough in step order, and a plain explanation of what the user does, what they see, and why.
- The chat experience must be polished: clear conversation structure, good streaming feel, readable answer cards, consistent spacing and type, keyboard and focus handling, helpful follow-ups.
- Self-review UI against the Digimarkets style guide (tokens in `web/src/styles/_tokens.scss`) before handing over: alignment, spacing, contrast, copy, consistency.
- State which standard each piece follows. Raise gaps openly; don't hide them.
- Write for a busy reader: lead with the answer, full sentences, no arrow chains.

## Commands

| Area | Install | Test | Run |
| --- | --- | --- | --- |
| `poc/` (Python 3.12) | `python3.12 -m venv .venv && .venv/bin/python -m pip install --require-hashes -r requirements-dev.txt` | `.venv/bin/python -m pytest -q` | `.venv/bin/python -m hkeli_poc` (mock Tableau, :8050) |
| `web/` (Node 22, Angular 21) | `npm ci` | `npm test` | `npm start` (:4200, proxies to the agent on :8050) |
| Both as containers | | | `docker compose -f compose.uat.yaml up --build` |

Pinned versions only. Change a Python dependency in `requirements*.in` and recompile; never hand-edit the locked files.

## Code Review Rules

### Figures come from data
Flag any change where a number, client name or ranking in an answer could come from the model instead of the Tableau rows, or where the figure check against the rows is bypassed.

### Public repo hygiene
Flag any name, email, credential, internal hostname, business-case figure or real client data added to the repo.

### Whole flows
Flag UI changes that add a screen or state without its empty, loading and error states, or without screenshots in the PR.
