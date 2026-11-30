# web/ (also the root of hk-eli-frontend)

This one file lives in two places: as `web/AGENTS.md` in `repos-3sds/hk-eli` (where it adds to the root `AGENTS.md`), and as the root `AGENTS.md` of `repos-3sds/hk-eli-frontend`, which is the UAT copy of `web/`. Edit it in `hk-eli`; the subtree split carries it across.

`hk-eli-frontend` is made with `git subtree split -P web`. It builds the widget image (nginx-unprivileged, OpenShift service `hk-eli-frontend`). It is the UAT demo; the shipping widget will be built natively in Digimarkets. No login for now.

**The source of truth is `repos-3sds/hk-eli`.** Its `AGENTS.md` holds the standing rules, and its `docs/project/` holds the project memory, the workstream tracker (`TASKS.md`) and the map of repos and approaches (`approaches.md`). Read them there before starting; update the tracker there when you finish.

## Rules

- In `hk-eli-frontend`, change only UAT files: `Dockerfile`, `openshift/`, `DEPLOY.md`, `.github/workflows/`. Any other code change starts in `hk-eli/web/` and comes across with a subtree split. If a task must change code here, port it back to `hk-eli` in the same task.
- Push only to `repos-3sds/hk-eli`, `hk-eli-backend` and `hk-eli-frontend`. Colleague repos are reference only; never push to them.
- No secrets, credentials or internal hostnames in code or config. In the bank, secrets come only from the bank's secrets service.
- Office zips contain no git information at all (no `.git*`, `.github/`, commit ids, registry or repo URLs) and leave out `AGENTS.md`, `.agents/` and `.codex/`.
- Nothing irreversible (merge to `main`, UAT deploy, deleting branches) without the product lead's typed go-ahead. Open draft PRs.
- Never skip or weaken a test to get green.

## Commands

- Angular 21 + Material, Node 22. Install: `npm ci`. Test: `npm test`. Run: `npm start`.
- nginx forwards `/api/stork/*` and `/tableau/*` to `API_URL` (default `http://hk-eli-backend:8080`). Every figure and client comes from the agent.
- The office registry refuses 23 pinned npm versions for a fresh `npm ci`; image builds need them synced or re-pinned. The Angular 22 upgrade is parked.
- Use the tokens in `src/styles/_tokens.scss`; no hard-coded colours. Every screen has empty, loading, error and success states, with screenshots in the PR.
