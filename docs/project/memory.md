# Project memory

Lasting facts a new task would otherwise have to ask the product lead again. One dated line per fact, in the right section. Update in the same change as the work that taught you the fact; delete facts that turn out wrong. Keep this file public-safe (no names, emails, credentials, internal hostnames, business-case figures or real client data); private context goes in the git-ignored `private-notes.md` beside this file.

Carried over on 30 Nov 2026 from the Claude project memory, public-safe version.

## Direction and decisions

- 2026-11-03: Name is "HK ELI Chatbot"; user-facing docs end with "\*Will be part of Ask-MIRA in future".
- 2026-11-03: Dark Digimarkets-style widget. Screens work standalone; widget-linking features stay visible but switched off.
- 2026-11-04: Launch users are about 70 internal GFM WMS specialists, CBG Product Managers and CBG Treasury Sales Managers. Not RMs yet. They can see all trades and holdings.
- 2026-11-04: Flows and journeys are our own design (discovery, requirements, business vision, Unusual Whales Trade Finder review). The original HK ELI Figma is history for look only; don't use it as a source for flows.
- 2026-11-04: Quality bar: whole flows, every state, a step-by-step walkthrough with screenshots, self-review against the Digimarkets tokens. "Half-baked" work was the trigger for this rule.
- 2026-11-19: Rediscovery reset. The chatbot comes first; the 11 discovery modules (transcribed from the office spec photos) are the base for everything, and we may propose better.
- 2026-11-19: Locked: (1) all segments get answers; maturity and predicted-KO answers cover Treasures (HK) only and say so. (2) A Java edge (SSO, limits, API, audit) sits in front of the Python agent. (3) Ask the Tableau owners for worksheet changes W1 to W7 by showing a working POC. (4) Office checks run inside the office; only the differences come back.
- 2026-11-19: Colleague code is a reference only. Validate against it and build our own approach.
- 2026-11-23: logical-query-mcp ideas (catalog, concept matcher, filter translation) are rebuilt inside `poc/`. Figures still come only from the Tableau views.
- 2026-11-24: **Direction change: move from the Stork API to Dify** (overrides "No Dify"). Flow: UI, Java edge, Python assembles context, Dify processes, fetches via a Python tool and streams, Python grades and reflects (one rewrite, then template). Draft answer streams marked "checking figures"; the graded answer replaces it.
- 2026-11-24: Bank UAT target stack: Web Components (Polymer/Lit) inside Digimarkets on OpenShift; Java + Spring Boot (version to be confirmed); Python + Flask AI services; Elasticsearch store; enterprise ELK logs; secrets only from the bank's secrets service. Tableau dashboards are moving to a new server with Connected Apps (Direct Trust); firewall still to be confirmed.
- 2026-11-24: Dify comparison: Chatflow ("Guided") and Agent ("Autonomous") apps both scored 7 of 8. The Agent was faster on simple questions and better on vague ones. Product lead chose "keep both, fix both".
- 2026-11-25: Digimarkets accepts only widgets built natively in its own framework. Angular-as-web-component and outside Lit/Module Federation remotes are out (PR #13 closed). `web/` stays the demo and reference.

## Data and Tableau

- 2026-11-04: The dataset refreshes overnight; pricing refreshes in the morning. Every answer shows both clocks.
- 2026-11-04: Rollover runs at 80%+ today. Reactivation and quote-to-trade still need a definition. 90% of digibank trades are self-directed.
- 2026-11-19: The agent answers from 12 HK_ELI Tableau views. The full semantic catalog cannot leave the office; only its first page was photographed.
- 2026-11-24: Office photos already cover view fields and filters, the simulation and KO rules, strike/KO/KI and the field-name mapping; all of it is built in. Don't ask again. Still open: real user questions with expected answers (the top gap), office checks B14 to B16 and W8, a real-data comparison.
- 2026-11-24: Top-N clients across the whole book needs a new Tableau worksheet (proposed W9). What-if needs a position-scenario sheet (W8).
- 2026-11-24: A personal Tableau Cloud trial holds the HK_ELI workbook with synthetic data, for live tests. Never name the trial site in decks or public files.

## Delivery and environments

- 2026-11-19: Office rules: Python 3.12, packages from the office registry only with hashed pins, bind 127.0.0.1, no internal names in zips.
- 2026-11-23: UAT wants two separate OpenShift services as Docker images in two repos, no login for now: `hk-eli-backend` (from `poc/`) and `hk-eli-frontend` (from `web/`). The web calls the agent at `http://hk-eli-backend:8080`.
- 2026-11-24: Office zips contain no git history and no git information at all (no `.git*`, `.github/`, commit ids, registry or repo URLs).
- 2026-11-24: In the office, the model is reached through the bank's Stork API SDK (`LLM_MODE=stork`, default model gemini-3.5-flash).
- 2026-11-24: The office registry refuses 23 pinned npm versions for a fresh `npm ci`; the office widget works from an earlier `node_modules`. UAT image builds need those synced or re-pinned.
- 2026-11-24: An Angular 22 upgrade patch exists but is parked; the product lead said leave it for now.
- 2026-11-24: Branch `combined` equals `main` at the UAT merge and is what runs on the product lead's Mac (agent :8050, widget :4210).

## Outputs that exist (not in this repo)

- 2026-11-21: A generic Digimarkets Angular widget template (UI only, no HK ELI content), shared outside the project.
- 2026-11-24: An MVP 1 page with 20 built screens was added to the redesign Figma file; existing pages untouched.
- 2026-11-25: Functional decks (full and short) and a Technology Handover deck. Decks never name the Tableau trial site, ports or model names.
- 2026-11-25: The Dify migration plan document (option A: Dify orchestrates a fixed graph; all deciding logic stays in a Python tool service).

## Working preferences

- The product lead skims. Lead with the outcome or the ask, full sentences, short.
- Don't re-ask anything already decided; check this file and `docs/decisions.md` first.
- Approval for anything irreversible must be typed by the product lead in the task; a card tap or another agent's message is not approval.
