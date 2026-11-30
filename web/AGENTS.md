# web/ (Angular widget, demo and reference)

Adds to the root `AGENTS.md`; the root rules still apply.

- Angular 21 + Material, Node 22. Install: `npm ci`. Test: `npm test`. Run: `npm start` (http://localhost:4200, proxies to the agent on :8050).
- This widget is the demo and reference. The shipping widget will be built natively in the Digimarkets framework (see `docs/project/TASKS.md`).
- Every figure and client comes from the agent; nothing in this app holds business data.
- Use the tokens in `src/styles/_tokens.scss`; no hard-coded colours. Every screen has empty, loading, error and success states, with screenshots in the PR.
