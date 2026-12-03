# 10 — Reproduction plan

## What the blueprint covers (as of 2026-12-02)

| Area | State |
|---|---|
| Public API contract (v1) | **Complete** — 69 endpoints + 32 field-level schemas (OpenAPI committed), pagination/sync/status/role/rate-limit/error semantics documented |
| Internal API surface | **~90%** — ~70 routes mapped with observed shapes; import/export/billing behaviors partially unobserved |
| Data model | **~90%** — team/project/storyboard/frame/field/comment/asset/revision/token/comment shapes from live payloads; gaps: membership/invitation field details, notification detail, template content |
| Frontend | **100% of the code** — all 36 app chunks (public CDN), route table, component map, editor UI layout |
| Realtime | **Complete** — 8 Pusher channel families + auth protocol observed; Yjs script collab identified |
| AI pipeline | **~85%** — full generate/poll/apply protocol, model (`openai` / `gpt-image-2.5-flare`), revision model, token economy, mention system; open: full option lists (modes/styles/models/resolutions), sketch & image-to-image inputs |
| Animatic | **~70%** — player architecture + audio.json; open: audio Lambda protocol (needs voiceover trigger) |
| Exports | **~60%** — formats + chunk + endpoints known; PDF cover/footer JSON shapes partially known; no export executed yet |
| Plans/gating | **Complete for Free** — 31-feature matrix + token economy; other plan tiers (name "studio" confirmed; full tier list not yet) |
| Third parties | **Complete inventory** with ids |

## Remaining gaps & how to close them

| # | Gap | Method | Mutating? |
|---|---|---|---|
| 1 | Exports: PDF/PPTX/XLSX execution + cover/footer/coverpages JSON shapes | Scenario: open Export menu per format, capture requests (PDF likely server-side) | No (files only) |
| 2 | Sharing: public `/p/{slug}` + `/s/` pages (unauthenticated), share settings API, password gating | Enable sharing on the demo storyboard (one write), capture share-settings calls, fetch public pages without auth | One demo-setting write |
| 3 | Settings pages: statuses CRUD, invites, API keys, notifications, subdomain, team members | Scenario: walk `/settings/team/…` pages, capture reads | No |
| 4 | Billing: checkout page structure, plan tier list, credits flow | Scenario: visit `/checkout/*` (read-only) | No |
| 5 | Audio Lambda: voiceover TTS protocol | Enter voiceover text in frame editor, trigger animatic audio render, capture Lambda call + `audio.json` | Writes demo-frame field |
| 6 | Import pipeline: auto_detect → breakdown → detect_cast → integrate_cast | Craft a small test file (CSV/shotlist), run an import, capture the pipeline | Creates a test storyboard |
| 7 | Auth flows: signup, 2FA, session/token mechanics | Fresh throwaway account through signup (user decision) | New account |
| 8 | AI option lists: all styles/models/resolutions/modes | UI inspection of the model/style pickers (no generation needed) | No |
| 9 | Internal `/admin/*` panel | Visit routes (permission-gated; likely 403/404 for non-staff) | No |
| 10 | Template content (7 templates on the demo team) | Open `/templates/{hashid}` views / capture template payloads | No |

## Reproduction levels

1. **UI clone** — unblocked today: complete frontend bundle + assets + fonts + CSS.
2. **Functional clone** — blueprint ~85% complete; close gaps 1–6 for full feature parity
   (each is a bounded capture/implementation task).
3. **Production parity** — bounded by substitutes, not knowledge:
   - Image gen: any OpenAI gpt-image-class access (Boords' own provider) or equivalent.
   - Vendors: Pusher (or self-hosted Ably/Soketi/WebSockets), Cloudinary, Mux, Stripe,
     Postmark, PostHog — all swappable with equivalent services.
   - Realtime: Pusher protocol is a published standard; the Yjs collab WS is a thin
     relay (Yjs + a WS server).

## Build notes (contract details a reproduction must match or consciously change)

- Dual identity: numeric ids + short hashids; slugs for URLs, share_slugs for public links.
- Cursor pagination (`limit`/`cursor`/`next_cursor`) + `updated_since` everywhere;
  JSON:API-ish envelopes on v2/v1.
- Frame fields: per-field **denormalized columns** (`reference`, `direction`, `voiceover`,
  `note_4…`) alongside a `field_data` JSON map; field ids mix built-ins with obfuscated
  custom ids (`Sh0tSz`); `frame_fields`/`frames` double-JSON-encoded in the v2 payload.
- Frame `status` and `generator_preferences` and `field_data` and `layer_data` are
  **JSON-in-string** columns.
- Generation: async job (`gc:{uuid}` request id) with status polling + explicit
  `apply`; token deduction at start; append-only revisions with `made_from` provenance
  (`source`, `kind`, prompt, style, camera, mentions, seed).
- Realtime: Pusher presence (user_info hash incl. base64 avatar) + private channels per
  entity; server-side auth endpoint; Yjs relay for scripts.
- Plan gating: server-computed feature matrix with upgrade CTAs + token quotas;
  watermark on Free exports; Studio unlocks mp4/versioning/passwords/2FA/subdomains/etc.
- Clients (non-account users) can comment, with `user.id = null` and S3-hosted avatars.
