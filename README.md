# Boords — Reverse Engineering & Reproduction

Research corpus for reproducing [Boords](https://app.boords.com) (storyboard + script app for video teams).
All findings are from black-box observation of the production app: an authenticated live capture
(REA `capture_browser_scenario` against a CDP-attached Chrome), static analysis of the complete
public JS bundle set, and the app's public API documentation + OpenAPI spec. Captured 2026-11-30 → 2026-12-06.

## Layout

```
docs/research/
  00-architecture.md       stack overview, origins, access method, capture methodology
  01-frontend.md           Vite/React app: state, components, route table, bundle inventory
  02-auth-and-config.md    auth mechanics, window.BoordsConfig, feature/plan gating
  03-api-internal.md       the web app's own API (/api, /account, *.json routes)
  04-api-public-v1.md      the public v1 API (69 endpoints, OpenAPI, semantics)
  05-data-model.md         entities & field-level shapes (from live payloads)
  06-realtime.md           Pusher channels, Yjs collab, event flows
  07-ai-peacock.md         the AI image pipeline (Peacock) — full generation protocol
  08-media-and-animatic.md animatic player, audio, Cloudinary/Mux/Filestack, exports
  09-third-parties.md      analytics/monitoring/support/referral stack
  10-reproduction-plan.md  blueprint status, remaining gaps, reproduction levels
  11-behavior-spec.md      UX spec: behavior of every UI surface (auth → exports → settings)
  12-design-language.md    design tokens (181 live dark vars), typography, motion, components
  13-information-architecture.md  object model, identity system, route tree, navigation
  14-configuration-reference.md   every settings surface + option list, Free-plan limits
evidence/
  boords-openapi.json      public API spec (as fetched 2026-12-02)
  js-bundle-inventory.md   all 35 app chunks: sizes + re-fetch URLs
  boords-i18n-en.json      complete extracted `en` UI dictionary (34 sections, 1036 strings)
  boords-theme-vars-dark.json  181 computed design tokens (live dark theme)
  boords-fonts.css         webfont faces (Matter, Ginto Nord)
  boords-guest-storyboard.json  public unauthenticated /s/{slug}.json payload
  README.md                what is committed here vs kept local-only
```

## Conventions

- Each doc marks provenance: **(observed)** = seen in a live capture, **(static)** = found in the
  bundles, **(spec)** = from the OpenAPI spec / public docs, **(inferred)** = derived.
- Credential-like values (account API token, CSRF, invite tokens) are redacted in this repo.
  The raw capture bundles contain them and are **kept local only, never committed**.
- IDs in the corpus (team `1127811` / `7QFYdn7`, user `1128868`, storyboard `2531774`) are from
  the "Howard Crow Team" workspace, which is entirely Boords-seeded demo content.
