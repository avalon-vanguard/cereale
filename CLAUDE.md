@AGENTS.md

## Before pushing

`pnpm run verify && pnpm run check`. Run both: `verify` skips the docs sync check, `check` skips lint and
tests. `check` fails on any uncommitted change in `docs/`, so commit your `docs/` changes first.

## Pitfalls

- `docs/cereale.js`, `meta.js`, `diagnostics.js`, `vendor/` and `.nojekyll` are generated and
  committed: run `pnpm run build:docs` and commit the result. `docs/index.html` and `page.js` are
  hand-written sources (the build only stamps the version into `index.html`): never regenerate or
  delete them.
- A tag does not publish. The npm release is `.github/workflows/release.yml`, run by hand.
- Coverage floors are above the shared 80 %: see `vitest.config.ts`.
