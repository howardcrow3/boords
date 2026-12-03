# 00 — Architecture overview

## Origins (observed live traffic, 2026-12-01/02)

| Origin | Role |
|---|---|
| `app.boords.com` | Rails app: HTML shell + all first-party APIs (`/api`, `/account`, `*.json`), public `/v1` API, `/openapi/latest.json`, Pusher auth endpoint. Behind **Cloudflare** (cf-ray/cf-cache-status headers; managed challenge blocks headless browsers). |
| `vite-assets.boords.com` | Static CDN for the entire Vite build (JS + CSS). **Publicly fetchable, no auth, no challenge.** All 35 chunks re-fetchable (see `evidence/js-bundle-inventory.md`). |
| `peacock.boords.com` | AI ("Peacock") image host: generated uploads (`/uploads/{team_id}/images/{uuid}-{large,small}.jpg`), default example sets (`/default-examples/{set}/{uuid}-small.jpg`, e.g. the `alder` demo storyboard + `/default-examples/library/…` reference assets). |
| `fonts.boords.com` | First-party font service; "Blackbird" family (`/blackbird/fonts.css`) via webfontloader. |
| `cdn.boords.com` | Referenced 3× in bundles (legacy asset host — purpose unobserved). |
| `boords-assets.s3.eu-west-1.amazonaws.com` | S3 (eu-west-1): example client avatars (e.g. "Ruth (client)"). |
| `boords.com` | Marketing + docs site (Next.js): public API docs (`/docs/public-api`), pricing, changelog, Canny. |
| `boords-collab-production-d68243f9e7a4.herokuapp.com` (wss) | Dedicated **Yjs collaboration WebSocket** for live script co-editing (in `BoordsConfig.CollabWsUrl`). |
| `ws-eu.pusher.com` (wss) | Pusher EU: presence + comment/frame channels (see 06). |
| `image.mux.com` | Mux CDN: sample/preview video. |
| Third parties | PostHog EU, Intercom, Canny, New Relic, FirstPromoter, Postmark/Rebound, browser-update.org (see 09). |

## Backend fingerprint (observed)

- **Ruby on Rails**: `x-runtime` + `x-request-id` response headers, Rails `authenticity_token`
  CSRF meta tag, `.json` suffix route conventions, Sidekiq (worker ids appear in frame
  generation state), i18n strings (a live "Translation missing: en.feature_restrictions…" bug
  was observed in the Free-plan feature CTA).
- **Cloudflare** in front of `app.boords.com`: a non-interactive challenge
  (`/cdn-cgi/challenge-platform/…/oneshot`) fires on storyboard pages; the managed challenge
  blocks datacenter/headless browsers — the capture ran against a real logged-in Chrome over CDP.

## Frontend fingerprint (observed/static)

- **Vite + React** SPA, Tailwind (utility classes throughout; custom `brand-*` palette),
  headlessui (tab component ids `headlessui-tabs-tab-N`), Redux Toolkit + **RTK Query**
  (`railsApi` slice; `fetchBaseQuery({ baseUrl: "/api" })`).
- Canvas: **fabric.js**; animation: GSAP (TweenLite); CRDT: **Yjs** (script collab).
- Export libs bundled: jspdf, exceljs, jszip, html2canvas, marked (markdown), DOMPurify.
- Media: Filestack picker, Mux player (signed tokens), Cloudinary direct upload.
- Full inventory + route table in [01-frontend.md](01-frontend.md).

## How this was captured (method + provenance)

1. **Access**: real Chrome with `--remote-debugging-port=9222` + isolated `--user-data-dir`,
   user logged in manually; REA attached passively over CDP. A scratch tab
   (`2DFD993102ACBA845804E00E756A1C94`) was used for all navigations; the user's tab was never
   touched.
2. **Captures** (REA `capture_browser_scenario`, connect mode, full request/response bodies +
   headers + websocket frames + console + storage):
   - dashboard load (2026-12-01T03:48Z) — 74 tx
   - storyboard page load (2026-12-02) — 81 tx
   - board → frame editor navigation — 96 tx
   - **live AI generation run** (prompt filled, Generate clicked) — 98 tx, full protocol
   - animatic/player view — 141 tx
3. **Static**: all 35 Vite chunks downloaded from `vite-assets.boords.com` (public) + the
   authenticated HTML shell (in-page fetch) + OpenAPI spec (in-page fetch).
4. **Local artifacts** (contain credentials — never committed; paths under the session temp dir):
   `boords-full-capture.bundle.json` (dashboard), `boords-storyboard-capture.bundle.json`,
   `boords-generate-capture.bundle.json`, `boords-generate2-capture.bundle.json`,
   `boords-animatic-capture.bundle.json`, `boords-shell.html`, `boords-openapi.json`
   (the clean copy lives in `evidence/`), `boords-js/` (35 chunks).

## REA tooling note

Capturing Boords exposed a real REA bug (fixed locally in the REA checkout, upstreamable):
`capture_browser_scenario` connect mode aborted with an unclassified `execution_failure` on any
page with a persistent `about:blank` child frame, because its service-worker policy check
treated `InvalidStateError` from `navigator.serviceWorker.getRegistrations()` as fatal.
Fix: treat a controller-less frame whose registrations can't be queried as
`registrations_unobservable` and continue (a later-controlled frame still fails the next check).
Location: `src/browser/PlaywrightScenarioServiceWorkers.ts` (`assertBlocked`).
