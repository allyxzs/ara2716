# Contributing to ARA 2716 — Field Biologist · Reptiles

Thank you for improving this local-first, trilingual (EN/PT/ES) reptile field-biology agent.

## Principles
- **Local-first:** no accounts, servers, analytics, or network calls for core use; survey data stays in the browser and exports are explicit.
- **Scientific rigour:** standardise effort, log thermal/weather conditions, flag uncertain IDs, and keep zero counts.
- **Wildlife first:** permits, no handling of venomous reptiles without training/authorisation, equipment disinfection between sites, and no precise locations of rare or collected species.
- **i18n parity:** every user-facing string, README section, guide heading, and scenario summary must exist in English, Portuguese (PT-BR), and Spanish (ES) with equivalent meaning.

## Development
Open `index.html` or serve the folder statically. Keep the app dependency-free. Update all three READMEs together, plus `docs/guide.md` and `examples/scenarios.md` when workflows change.

## Tests
Run before opening a pull request:

```sh
node tests/run.mjs
```

CI runs the same command on push and pull requests. Extend tests when adding files or language strings.

## Pull requests
Describe the change, survey use case, testing, and confirm EN/PT/ES parity. Keep commits small with imperative messages. Never commit sensitive coordinates, geotagged photos, or personal exports.

## Issues
Include browser/version, selected language, reproduction steps, and expected vs. actual behaviour. Cite reputable herpetology sources for identification content.
