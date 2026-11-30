# Repositories and approaches

A map of every repository and every approach tried on HK ELI, with its status today, so a new task knows what is current, what is superseded and where the work lives. Update a row when an approach changes state. As of 30 Nov 2026.

## Repositories

| Repository | Role | May we push? | Codex environment? |
| --- | --- | --- | --- |
| `repos-3sds/hk-eli` (public) | Source of truth: agent (`poc/`), demo widget (`web/`), docs, project memory and tracker | Yes | Yes, the main one |
| `repos-3sds/hk-eli-backend` (private) | UAT copy of `poc/` as its own repo and Docker image, made with `git subtree split -P poc` | Yes | Yes, for UAT image and deploy work only |
| `repos-3sds/hk-eli-frontend` (private) | UAT copy of `web/` as its own repo and Docker image, made with `git subtree split -P web` | Yes | Yes, for UAT image and deploy work only |
| Colleague Stork AI repo | Office-style Stork pipeline. Reference only | **Never** | No. Read a local clone on the Mac |
| Colleague HK_ELI repo | Earlier backend. Reference only | **Never** | No |
| logical-query-mcp (private, other owner) | Generic SQL semantic layer over MCP. Reference only; its ideas are rebuilt inside `poc/` | **Never** | No |

Exact names and local paths of the colleague repos are in `private-notes.md`.

**Which repo to change.** Make code changes in `hk-eli` first (`poc/` or `web/`), then bring them to the UAT repo with a subtree split of that folder. Change `hk-eli-backend` or `hk-eli-frontend` directly only for UAT-only files (Dockerfile, `openshift/`, `.github/workflows/`), and port anything else back to `hk-eli` in the same task. Default branch of both UAT repos should be `main` (`hk-eli-backend` still pointed at an old branch on 30 Nov).

## Approaches

| Approach | Status | Where it lives | Notes |
| --- | --- | --- | --- |
| Python agent with Stork/Gemini (code decides, model words, figures checked against Tableau rows) | **Current on `main`**; orchestration being moved to Dify | `poc/hkeli_poc/stork/` (`understand.py`, `plan.py`, `pipeline.py`, `agent.py`), `llm.py` | In the office the model is reached through the bank's Stork API SDK (`LLM_MODE=stork`). The deciding logic stays in Python whatever orchestrates it |
| Dify orchestration: Chatflow ("Guided") and Agent ("Autonomous") | **Current direction** (since 24 Nov), blocked on a live test and bank Dify details | Draft PR #26: `poc/hkeli_poc/flow/`, `poc/dify/*.yml`, `/mcp` tools `eli_ask`, `eli_views`; plan doc in project files | `ORCHESTRATOR=native|local|dify|dify_agent`. Both apps 7 of 8 on the comparison; keep both. Office Dify runs in the bank UAT environment; the plan is to expose our Python tools (`/mcp`, `/tools/*`) to it |
| logical-query concepts (catalog, concept matcher, filter-value translation) | **Done**, inside the agent | `poc/hkeli_poc/catalog/`, `stork/concepts.py`, `stork/values.py` | Calling logical-query-mcp itself is later, only if the bank has a SQL copy of the data |
| MariaDB store | **Review**, likely superseded | PR #14 | UAT store is Elasticsearch now |
| Tableau views and embedding | **Current** | `poc/hkeli_poc/mock_tableau.py`, `tableau_real.py`, `stork/tableau_client.py`, `poc/tableau/HK_ELI.twbx`; widget `features/chat` | `TABLEAU_EMBED=embed|link|off`; `TABLEAU_MODE=real` points at the synthetic trial site for live tests. Bank dashboards are moving server with Connected Apps |
| What-if simulation (stock move, Market Spot 100 to 80%) with slider driving embedded views | **Done** (PRs #15 to #24) | `stork/scenario.py`, widget `eli-scenario-card` | Needs worksheet W8 for real positions |
| Intent understanding (rules confidence, Gemini only when unsure, "Did you mean" chips) | **Done** (PR #19) | `stork/understand.py`, variant bench in `poc/tests/` | 168-case bench + 42 held-out |
| Angular 21 widget (Today, Chat, Prompts) | **Demo and reference**; not the shipping widget | `web/` | Digimarkets accepts only native widgets. Angular 22 upgrade patch parked |
| Angular as a web component / Module Federation remote | **Dropped** 25 Nov (PR #13 closed) | none | Digimarkets doesn't accept it |
| Native Digimarkets widget (Web Components, Polymer/Lit) | **Next**, blocked on the Digimarkets framework kit | none yet | Map Today, Chat, Prompts onto its components; Chat flow first |
| UAT OpenShift packaging (two images, no login) | **Done** (PR #25) | `poc/Dockerfile`, `poc/openshift/`, `web/Dockerfile`, `web/openshift/`, `compose.uat.yaml`, the two UAT repos | Office registry refuses 23 pinned npm versions; UAT build needs them synced or re-pinned |
| Office zips | **Done**, rule locked | `poc/office/make_clean_zip.py`; zips in project files | No git info at all; also leave out `AGENTS.md`, `.agents/`, `.codex/` |
| Java edge (SSO, identity, limits, audit) | **To build** | none | Waits on the Spring Boot version |
| Elasticsearch store | **To build** | none | Replaces SQLite/MariaDB in UAT |
| Earlier RM-first UI (Today, Ideas, Shelf, hand-offs) and Java `gateway/` | **Set aside** 19 Nov | Backup tags `backup/2026-11-20/<branch>`; PRs #1 to #7 | Don't revive without the product lead |
| Functional and Technology Handover decks | **Done** 25 Nov | Project files (not this repo) | Never name the Tableau trial site, ports or model names in decks |
| Figma MVP 1 page (20 built screens) | **Done** 24 Nov | Redesign Figma file (link in private notes) | Existing Figma pages untouched; old Figma flows are not a source |
| Generic Digimarkets Angular widget template | **Done** 21 Nov | Project files | UI only, no HK ELI content |
