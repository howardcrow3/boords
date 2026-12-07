# Evidence

Committed artifacts (clean, no credentials):

| File | What |
|---|---|
| `boords-openapi.json` | Public API v1 spec (OpenAPI 3.0.1, 264KB) as fetched 2026-12-02 from `https://app.boords.com/openapi/latest.json` |
| `js-bundle-inventory.md` | All 36 app chunks: filenames, sizes, public re-fetch URLs |
| `boords-guest-storyboard.json` | **Public, unauthenticated** guest payload `GET /s/oom8p1.json` (10.5KB) as fetched 2026-12-03 from a cookie-free Chrome context — the review-page bootstrap model (doc 05). No credentials/PII (verified). |
| `boords-i18n-en.json` | Complete extracted `en` UI dictionary from the entry chunk (34 sections, 1,036 leaf strings) — the authoritative label/tooltip/empty-state/error catalog (doc 11). Extracted 2026-12-06 from `reactapp-nitr7ps2.js`. No PII (verified). |
| `boords-theme-vars-dark.json` | 181 computed design tokens (live dark theme, 2026-12-06) — doc 12. |
| `boords-fonts.css` | Webfont face declarations (`fonts.boords.com/blackbird/fonts.css`): Matter (3 faces) + ABC Ginto Nord Medium — doc 12. |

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
- `boords-export-pdf-capture.bundle.json` — PDF export modal + generation (client-side; 178 tx)
- `boords-export-slides-capture.bundle.json` — export panel + slides modal open
- share-modal capture (in the retained REA session; scenario `ev_2982…`)
- `boords-demo-storyboard.pdf` — the exported demo PDF (8.97MB, 5 pages, Free watermark)
- `boords-guest-review-capture.json` + `boords-guest-review.png` — incognito guest page
- `boords-shell.html` — authenticated HTML shell (99KB, contains BoordsConfig + CSRF)
- `boords-js/` — 36 downloaded JS chunks (public, re-fetchable; safe but bulky)
