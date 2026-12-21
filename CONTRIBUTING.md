# Contributing to ARA 2944 — Home Guardian · Shopping

Thanks for improving ARA 2944, a local-first, trilingual (EN/PT/ES) Home Guardian agent for Shopping. Welcome: expiry/stock alerts, allergen and safety checks, budget guards, emergency checklists, translation fixes, new scenarios in `examples/scenarios.md`.

## Principles
- **Local-first:** no accounts, servers, analytics or network calls. Health, allergy and budget data stay in the browser.
- **Trilingual parity (i18n):** every user-facing string exists in English, Portuguese (pt-BR) and Spanish. Change one, update all three; keep `README.md`, `README.pt-BR.md` and `README.es.md` in sync.
- **Single-file app:** the agent lives in `index.html`, dependency-free, offline after first load.
- **Safety first:** alerts must be clear, conservative and never medical advice beyond "check the label / consult a professional".

## Development
1. Open `index.html` or serve the folder statically.
2. Edit `index.html`, `docs/guide.md` or `examples/scenarios.md`.
3. Run tests before committing:

```bash
node tests/run.mjs
```

CI runs the same command on push and pull request.

## Pull requests
- One topic per PR; explain the safety or budget benefit in any of the three languages.
- Confirm `node tests/run.mjs` passes; note manual checks (browser, language, alerts).
- Update `CHANGELOG.md` under "Unreleased" for behaviour changes.

## Translations
Use everyday vocabulary — expiry/validade/caducidad, allergy/alergia/alergia, emergency/emergência/emergencia — with locale-aware dates and currency.
