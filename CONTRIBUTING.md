# Contributing to ARA 3025 · Dreamer · Mythology

Thank you for helping improve this local-first, trilingual (EN/PT/ES) dreams and fantasy agent.

## Principles
- **Local-first:** `index.html` must work offline in a browser, with no account, tracking or required network calls. User text stays on the device unless the user exports it.
- **Trilingual parity:** every user-facing string, prompt and document change must be made in English, Portuguese and Spanish together. Keep `README.md`, `README.pt-BR.md` and `README.es.md` in sync, and mirror guide or scenario updates across EN/PT/ES.
- **Mythology and role fit:** contributions should serve the Dreamer role — dream fragments, guardians, omens and gentle continuations — without medical or psychological claims.
- **Small, specific commits:** one clear change per commit, with a descriptive message.

## Before you commit
1. Open `index.html` locally and try the flow in all three languages.
2. Run the test suite:

   ```sh
   node tests/run.mjs
   ```

3. Fix any failure and re-run until the suite passes. CI runs the same command on push and pull requests.
4. Check that new text appears in EN, PT and ES, and that no language is left with placeholder wording.

## Pull requests
Describe what changed, which languages were touched, and how you tested it. Screenshots are welcome for visual changes. Please do not add dependencies, build steps or external fonts/scripts; the page should remain a single self-contained file.

## Português
Contribua mantendo o princípio local-first, a paridade trilíngue EN/PT/ES e o foco do Dreamer em sonhos e mitologia. Antes de enviar, abra `index.html` nos três idiomas e execute `node tests/run.mjs` até passar.

## Español
Contribuye manteniendo el principio local-first, la paridad trilingüe EN/PT/ES y el enfoque del Dreamer en sueños y mitología. Antes de enviar, abre `index.html` en los tres idiomas y ejecuta `node tests/run.mjs` hasta que pase.
