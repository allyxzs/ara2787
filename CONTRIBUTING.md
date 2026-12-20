# Contributing to ARA 2787 — Wildlife Chronicler · Bats

Thank you for helping improve this local-first, trilingual (EN/PT/ES) wildlife agent for chronicling bats. Welcome contributions include chronicle prompts, seasonal writing guides, local bat folklore (with sources and permission), translations, accessibility fixes and tests.

## Ground rules
- **Local-first, always.** No accounts, no analytics, no network calls, no tracking. Chronicles stay in the browser (`localStorage` under the `ara2787:` namespace).
- **i18n parity.** Every user-facing string must exist in English, Português (pt-BR) and Español in the same change, including the three READMEs and `docs/guide.md`.
- **Honest storytelling.** Label folklore as folklore and observation as observation; never invent sightings, and mark uncertain identifications as probable or possible.
- **Wildlife ethics.** Never encourage handling bats, entering closed roosts, bright lights on colonies, or publishing exact sensitive locations in a story.

## Development
1. Open `index.html` in a browser — there is no build step.
2. Make your change, keeping the page self-contained.
3. Run the tests before committing:

```sh
node tests/run.mjs
```

All tests must pass; extend `tests/run.mjs` for new behaviour and its EN/PT/ES strings.

## Commits and pull requests
Use small, focused commits with clear messages. Describe what changed, why, and how you tested it. Never include private chronicles, real roost coordinates or personal data.

## Translations
Native-speaker review is valued, especially for narrative tone. Keep local names for bats with a gloss, and scientific names in italics.
