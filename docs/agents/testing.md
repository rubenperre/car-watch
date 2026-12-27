# Testing: car-watch

How to test and check this project. The hub skills (`/implement`, `tdd`, `code-review`) read this file to find the
commands.

- **Test command:** `npm test` in `scanner/`
- **Single test file:** `npx vitest run test/<file>.test.ts` in `scanner/`
- **Typecheck / lint:** `npm run typecheck` in `scanner/`; `npm run build` in `app/` (typechecks, then builds)
- **Format:** none configured
- **Before a pull request:** all three above pass; CI runs the same. New scanner behaviour gets a unit test in `scanner/test/` with inline fixtures and no network.
