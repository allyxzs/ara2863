# Contributing to ARA 2863 — Time Chronicler · Manuscripts

Thank you for helping improve this local-first, trilingual history and heritage agent.

## Ground rules
- **Local-first:** the page must keep working from `index.html` without a server, account or network call. No trackers, remote fonts or third-party scripts.
- **i18n parity:** every user-facing string exists in English, Portuguese (pt-BR) and Spanish. Update all three in the same commit, keeping terms for eras, calendars, indictions and feast days consistent.
- **Transparent dating:** examples keep the date as written beside any conversion, name their anchors, and show ranges where sources disagree. Never silently modernise a date.
- **Small commits:** one concern per commit with a clear message.

## Before you commit
1. Open `index.html` locally and switch through EN, PT and ES.
2. Run the tests:

   ```sh
   node tests/run.mjs
   ```

   CI runs the same command on push and pull request.
3. Check `docs/guide.md` and `examples/scenarios.md` still agree across languages.

## Reporting problems
Open an issue with browser, language, workflow step, expected versus actual behaviour, and the calendar conversion involved if dating is the issue.

## Português
Mantenha o caráter local-first, a paridade EN/PT/ES e a datação transparente, com a data original ao lado da conversão. Antes do commit, abra `index.html`, alterne os idiomas e execute `node tests/run.mjs`.

## Español
Mantenga el carácter local-first, la paridad EN/PT/ES y la datación transparente, con la fecha original junto a la conversión. Antes del commit, abra `index.html`, cambie de idioma y ejecute `node tests/run.mjs`.
