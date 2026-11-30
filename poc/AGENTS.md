# poc/ (Python agent)

Adds to the root `AGENTS.md`; the root rules still apply.

- Python 3.12. Install: `python3.12 -m venv .venv && .venv/bin/python -m pip install --require-hashes -r requirements-dev.txt`. Test: `.venv/bin/python -m pytest -q`. Run: `.venv/bin/python -m hkeli_poc` (mock Tableau, model off, http://127.0.0.1:8050).
- Code picks the view, filters and figures; the model only reads the question and words the answer. Every figure is checked against the rows. Never weaken that check.
- Pinned, hashed dependencies only. Change `requirements*.in` and recompile; never hand-edit the locked files.
- Bind to 127.0.0.1 except inside the container (`ALLOW_PUBLIC_BIND=true`).
- Office runbook: `OFFICE.md`, checks: `OFFICE-CHECKLIST.md`. Office zips follow the root zip rule.
