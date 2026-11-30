---
name: hk-eli-status
description: Final self-check before an HK ELI PR or report - public-repo hygiene, quality bar, tracker and memory updated. Use at the end of every workstream or when asked to check a branch.
---

# HK ELI final check

Run each check and fix what fails before reporting.

1. **Public repo hygiene.** Search the diff (`git diff origin/main...HEAD`) for emails, people's names, tokens or keys, internal hostnames, business-case figures and real client data. `docs/project/private-notes.md` must not be staged.
2. **Office zip rule** (only if you built a zip): no `.git*`, `.github/`, commit ids, registry or repository URLs inside it.
3. **Tests** for every folder you changed pass, with the command and result written in the PR.
4. **Quality bar** (UI changes): empty, loading, error and success states exist and have screenshots; tokens from `web/src/styles/_tokens.scss` are used, no hard-coded colours.
5. **Figures come from data:** no number, client or ranking in an answer comes from the model.
6. **Tracker and memory:** your row in `docs/project/TASKS.md` and any lasting fact in `docs/project/memory.md` are updated in this branch.
7. **Push targets:** the remote is one of `repos-3sds/hk-eli`, `hk-eli-backend`, `hk-eli-frontend`.

Report: a pass/fail line per check, then what you fixed.
