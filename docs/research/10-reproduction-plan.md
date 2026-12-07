# 10 — Reproduction plan

## What the blueprint covers (as of 2026-12-06)

| Area | State |
|---|---|
| Public API contract (v1) | **Complete** — 69 endpoints + 32 field-level schemas (OpenAPI committed), pagination/sync/status/role/rate-limit/error semantics documented |
| Internal API surface | **~95%** — ~80 routes mapped with observed shapes incl. the server-side export job API + public guest routes; import/billing page internals unobserved |
| Data model | **~95%** — all core entities incl. the **public guest model** (committed sample); gaps: membership/invitation field details, notification detail, template content, AE/Premiere deliverable internals |
| Frontend | **100% of the code** — all 36 app chunks (public CDN), route table, component map, editor UI layout, export/share modal structures |
| UX / design / IA | **Specified** (2026-12-06) — behavior spec for every surface (doc 11), complete design-token inventory: 181 live dark vars + light block + fonts + motion constants (doc 12), object/identity/route IA (doc 13), full configuration catalog incl. Free-plan limits (doc 14). Remaining: settings-page *internals* and checkout pages (live walks — open gaps 1–2) |
| Realtime | **Complete** — 8 Pusher channel families + auth protocol observed; Yjs script collab identified |
| AI pipeline | **~85%** — full generate/poll/apply protocol, model (`openai` / `gpt-image-2.5-flare`), revision model, token economy, mention system; open: full option lists (modes/styles/models/resolutions), sketch & image-to-image inputs |
| Animatic | **~85%** — player + audio-upload protocol (20MB/13min, Lambda processing, ripple edit, subtitles, mismatch redistribution) + MP4 server-render flow; open: audio Lambda wire protocol, MP4 render API |
| Exports | **~95%** — **PDF executed live (client-side, watermark verified)**; slides modal (PPTX locked / client ZIP); **server-side download-job API fully decoded** (start/poll/cancel/email); AE/Premiere/DOCX/XLSX protocols known; open: actual paid-format bytes |
| Sharing | **~90%** — share modal (review link, reviewer emails, 5 permission + 10 appearance toggles, passphrase/defaults = paid), **public guest page + payload captured unauthenticated**, project-share gating observed; open: share_recipients member API, team-access tab |
| Plans/gating | **Complete** — 2026 tier slugs (`v2026_free/solo/pro/team/agency`), 31-feature Free matrix, token economy, "studio"/"Professional"/trialing naming, Stripe billing |
| Third parties | **Complete inventory** with ids |

## Gap log (state as of 2026-12-06)

**Closed this session:**
- **Exports** (was gap 1) — PDF executed live (client-side; watermark verified in output);
  slides modal decoded (PPTX paid-locked, Images client-ZIP); the server-side
  download-job API decoded in full (doc 08); AE/Premiere/DOCX/XLSX flows + gating mapped.
- **Sharing** (was gap 2, mostly) — share modal fully mapped (link, reviewer emails,
  permissions ×5, appearance ×10, paid passphrase/defaults); **public guest page + payload
  captured unauthenticated** (incognito CDP context; `evidence/boords-guest-storyboard.json`
  committed); project share `/p/{slug}` gating observed (→ login when off); Cloudflare
  managed-challenge behavior characterized (blocks non-browser clients, passes real Chrome).
- **Plan tiers** (was part of gap 4) — full 2026 slug list + naming map; Stripe confirmed.

**Still open:**

| # | Gap | Method | Mutating? |
|---|---|---|---|
| 1 | Settings pages: statuses CRUD, invites, API keys, notifications, subdomain, team members | Scenario: walk `/settings/team/…` pages, capture reads | No |
| 2 | Billing: checkout page structure + per-plan pricing + credits flow | Scenario: visit `/checkout/*` (read-only) | No |
| 3 | Audio Lambda wire protocol (voiceover TTS) + MP4 render API | Upload a small audio file to the demo animatic (or trigger TTS); capture Lambda + render job | Writes demo content |
| 4 | Import pipeline: auto_detect → breakdown → detect_cast → integrate_cast | Craft a small test file (CSV/shotlist), run an import, capture the pipeline | Creates a test storyboard |
| 5 | Auth flows: signup + onboarding, 2FA, session/token mechanics, Google OAuth exchange | Fresh throwaway account (user decision); Google OAuth needs a Google account | New account |
| 6 | AI option lists: all styles/models/resolutions/modes (sketch, image-to-image inputs) | UI inspection of the frame-editor pickers (no generation needed) | No |
| 7 | Internal `/admin/*` panel | Visit routes (permission-gated; likely 403/404 for non-staff) | No |
| 8 | Template content (7 templates on the demo team: Commercial, Social Reels/Square/Portrait, Animation, …) | `/templates/{hashid}` views are Studio-gated on Free; payloads already partially captured (ids + field sets in dashboard capture) | No |
| 9 | Paid export artifacts (PPTX/XLSX/AE/XML bytes) | needs a paid team — or infer from the client code (pptxgenjs/exceljs/classic AE script) | — |
| 10 | share_recipients / team-access member APIs | Share modal TEAM ACCESS tab (member roles/invite) | No |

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
