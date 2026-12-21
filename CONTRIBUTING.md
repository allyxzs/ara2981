# Contributing to ARA 2981 — Organizer · Reading at Home

Thank you for helping improve this local-first, trilingual home reading agent.

## Ground rules
- **Local-first:** the page must work from `index.html` with no account, backend, tracking, or required network calls. Inventory and lending data stay in `localStorage` under `ara2981:`, with export/clear controls.
- **i18n parity:** every user-visible string must exist in English, Portuguese (pt-BR), and Spanish with the same keys. Update all three READMEs together when behaviour changes.
- **Accessibility:** semantic HTML, visible focus, contrast, keyboard operation, and labelled controls.
- **Small, specific changes:** one concern per commit; name the organising situation it helps (shelves, queue, lending, duplicates).

## Develop and test
1. Open `index.html` in a browser or serve the folder statically.
2. Try the full flow in EN, PT, and ES, including reload persistence and clearing data.
3. Run before committing:

```sh
node tests/run.mjs
```

CI runs the same command. Never commit secrets, personal inventories, or generated files.

## Pull requests
Explain what changed, why it helps an Organizer of a home library, how you tested it, and confirm EN/PT/ES parity plus `node tests/run.mjs` passing.
