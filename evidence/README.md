# Evidence

Committed artifacts (clean, no credentials):

| File | What |
|---|---|
| `boords-openapi.json` | Public API v1 spec (OpenAPI 3.0.1, 264KB) as fetched 2026-12-02 from `https://app.boords.com/openapi/latest.json` |
| `js-bundle-inventory.md` | All 36 app chunks: filenames, sizes, public re-fetch URLs |

## Kept local only — never commit

The raw capture bundles and the authenticated HTML shell contain **live credentials and
PII** (account API token, CSRF token, invite tokens, email). They live in the capture
session's temp dir and are reproducible on demand (method in
`docs/research/00-architecture.md`):

- `boords-full-capture.bundle.json` — dashboard load (74 tx, full bodies)
- `boords-storyboard-capture.bundle.json` — storyboard page (81 tx)
- `boords-generate-capture.bundle.json` — board → editor navigation (96 tx)
- `boords-generate2-capture.bundle.json` — **live AI generation run** (98 tx, full protocol)
- `boords-animatic-capture.bundle.json` — animatic/player view (141 tx)
- `boords-shell.html` — authenticated HTML shell (99KB, contains BoordsConfig + CSRF)
- `boords-js/` — 36 downloaded JS chunks (public, re-fetchable; safe but bulky)
