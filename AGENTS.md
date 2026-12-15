# AGENTS.md

Gmail Filter Builder: a single static `index.html` (markup, CSS, JS)
that builds Gmail filters in the browser and exports/imports Gmail's
own Atom XML. No backend, no build, no dependencies. The defining
claim is privacy: zero third-party requests, enforced by a CSP with
`connect-src 'none'`.

## Commands

- Run: open `index.html`, or `python3 -m http.server 8000` and visit
  `http://localhost:8000/` (closest to the deployed site).
- Test: `node --test tests/gmail-xml.test.js` (Node 24 in CI; the
  suite is zero-dependency and runs the page's real scripts in a
  stub DOM via the `window.__gmailFilterBuilder` seam).
- Lint/typecheck/build: none — there is no build step.

Done means the test suite passes and is reported with its real
count. Never claim a gate passed without running it.

## Boundaries

Always:
- Keep the XML property names exactly Gmail's (`shouldArchive`, not
  `shouldSkipArchive`; size is `size` + `sizeOperator` + `sizeUnit`).
  `propsFor()` / `parseFiltersFromXML()` are the load-bearing
  contract; the round trip is test-covered.
- Starter examples (`example: true`) never export, never count
  toward the 1,000 limit, and are never reviewed by Security check /
  Merge Similar / Missing labels.
- The stored theme value is the mode (light/dark/auto), never the
  resolved theme; `data-theme` carries the resolved theme and the
  CSS never branches on `prefers-color-scheme`.
- Editing either inline script means recomputing its sha256 in the
  CSP meta — the privacy guard test fails until they match.
- Grid tracks that hold user text are `minmax(0,1fr)`, never plain
  `1fr` (long unbreakable names blow out the dialog otherwise).

Ask first:
- Adding any dependency, framework, or build step.
- Splitting `index.html` into modules (the staff review proposes it;
  it is a deliberate decision, not a drive-by).
- Anything that makes a network request — it breaks the privacy
  claim and the CSP.

Never:
- Weaken or delete guard tests (CSP hashes, noreferrer, scrollbars,
  theme tokens) to go green.
- Ship README image links before the image files exist; screenshots
  are real captures, never mocks.
- Re-add filter reordering or brand renames — both were built,
  reviewed, and removed on purpose (see docs/STAFF-REVIEW.md).

## Further context

- `README.md` — user-facing truth; keep it accurate when behavior
  changes (features, layout, privacy claim).
- `docs/STAFF-REVIEW.md` — read before structural changes; append a
  dated note per shipped change.
- `docs/GAS-VERSION.md` — Apps Script companion sketch; read before
  proposing sync/live-edit features. Not built.
- `docs/DEMO-SETUP.md` + `demo/demo-filters.xml` — tutorial scenes;
  read before changing starter examples or review-tool output.
- `docs/workflows.md` — what CI runs and why.
