# poc/ (also the root of hk-eli-backend)

This one file lives in two places: as `poc/AGENTS.md` in `repos-3sds/hk-eli` (where it adds to the root `AGENTS.md`), and as the root `AGENTS.md` of `repos-3sds/hk-eli-backend`, which is the UAT copy of `poc/`. Edit it in `hk-eli`; the subtree split carries it across.

`hk-eli-backend` is made with `git subtree split -P poc`. It builds the Python agent API image (OpenShift service `hk-eli-backend`, port 8080, `/healthz`, `/readyz`). No login for now.

**The source of truth is `repos-3sds/hk-eli`.** Its `AGENTS.md` holds the standing rules, and its `docs/project/` holds the project memory, the workstream tracker (`TASKS.md`) and the map of repos and approaches (`approaches.md`). Read them there before starting; update the tracker there when you finish.

## Rules

- In `hk-eli-backend`, change only UAT files: `Dockerfile`, `openshift/`, `DEPLOY.md`, `.github/workflows/`. Any other code change starts in `hk-eli/poc/` and comes across with a subtree split. If a task must change code here, port it back to `hk-eli` in the same task.
- Push only to `repos-3sds/hk-eli`, `hk-eli-backend` and `hk-eli-frontend`. Colleague repos are reference only; never push to them.
- No secrets, credentials or internal hostnames in code or config. In the bank, secrets come only from the bank's secrets service.
- Office zips contain no git information at all (no `.git*`, `.github/`, commit ids, registry or repo URLs) and leave out `AGENTS.md`, `.agents/` and `.codex/`.
- Nothing irreversible (merge to `main`, UAT deploy, deleting branches) without the product lead's typed go-ahead. Open draft PRs.
- Never skip or weaken a test to get green.

## Commands

- Python 3.12. Install: `python3.12 -m venv .venv && .venv/bin/python -m pip install --require-hashes -r requirements-dev.txt`. Test: `.venv/bin/python -m pytest -q`. Run: `.venv/bin/python -m hkeli_poc` (:8050; in the container :8080).
- Code picks the view, filters and figures; the model only words the answer; every figure is checked against the rows. Never weaken that check.
- Pinned, hashed dependencies only.
- Bind to 127.0.0.1 except inside the container (`ALLOW_PUBLIC_BIND=true`). Office runbook: `OFFICE.md`; checks: `OFFICE-CHECKLIST.md`; clean zips: `office/make_clean_zip.py`.
