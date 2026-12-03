# 07 — AI image pipeline ("Peacock")

The most complete gap closed by live capture: a real generation was executed
(prompt filled + Generate clicked, 2026-12-02) and the full protocol observed.

## Headline finding

**Peacock is a wrapper around OpenAI image models.** The generation request explicitly sends
`provider: "openai"`, and the response returns
`resolved_provider: "openai"`, `resolved_model: "gpt-image-2.5-flare"` — matching the UI
model selector label **"GPT Image 2.5 Flare"**. No proprietary model in the loop
(inferred: "Flare" is their tier/variant name for the gpt-image-2.5 class).

## Generation protocol (observed, frame 32287583)

### 1. Start — `POST /api/frames/{frame_id}/frame_generation_revisions`

```json
{ "data": { "attributes": {
    "prompt": "Wide shot of a woman with dark hair wearing a rust jacket, standing at a wooden kitchen island, warm morning light through a window",
    "use_source_image": false,
    "generation_mode": "canvas_create_text",
    "style": "sketch",
    "resolution": "0.5K",
    "provider": "openai",
    "reference_frame_ids": [],
    "reference_asset_ids": [],
    "mentioned_reference_assets": []
} } }
```

Response 200 (immediate):

```json
{ "data": { "attributes": {
    "request_id": "gc:{uuid}",              // "gc:" prefix = generation request
    "status": "processing",
    "queue_position": null,
    "requested_style": "sketch",   "resolved_style": "sketch",
    "requested_provider": "openai", "resolved_provider": "openai",
    "resolved_model": "gpt-image-2.5-flare",
    "requested_resolution": "0.5K", "resolved_resolution": "0.5K",
    "revisions": [],
    "active_revision_id": null,
    "pending_request_id": "gc:{uuid}"
} } }
```

**Token deduction happens here** (team token count 8→7 observed at this step, before
completion).

### 2. Poll — `GET /api/frames/{frame_id}/frame_generation_revisions/status?request_id=gc:{uuid}`

Client polls ~1.5–4s apart (7 polls observed over the ~25s job).

### 3. Apply — `PUT /api/frames/{frame_id}/frame_generation_revisions/{revision_id}/apply`

```json
{ "data": { "attributes": { "generation_request_id": "gc:{uuid}" } } }
```

Response 200:

```json
{ "data": { "attributes": {
    "frame": { "id": 32287583,
               "background_image_url": "https://peacock.boords.com/uploads/1127811/images/{uuid}-large.jpg",
               "large_image_url":      "…{uuid}-large.jpg",
               "thumbnail_image_url":  "…{uuid}-small.jpg",
               "layer_data": {}, "generator_processing": false,
               "generator_error": null, "generator_sidekiq_worker_id": null },
    "revisions": [ { "id": 3160565, "type": "edit",
                     "thumbnail_url": "…{uuid}-small.jpg", "large_url": "…{uuid}-large.jpg",
                     "position": 0, "created_at": "…",
                     "locked": false, "locked_at": null, "locked_by": null,
                     "made_from": { "version": 1, "source": "generate", "kind": "text",
                                    "prompt": "…", "style": "sketch", "camera": null,
                                    "mentioned_reference_assets": [],
                                    "reference_asset_ids": [], "reference_frame_ids": [] } } ],
    "active_revision_id": 3160565,
    "pending_request_id": null
} } }
```

Then the client re-fetches `GET /api/tokens/{team_id}` (7) and loads the two image sizes.

## Revisions model

- Append-only list per frame; each revision: `{id, type: "original"|"edit", thumbnail_url,
  large_url, position, created_at, locked, locked_at, locked_by, made_from}`.
- `type: "original"` = the frame's first image (demo frames: `source: "example"`).
- `made_from` records provenance: `version, source ("example"|"generate"), kind ("text"),
  prompt, style, camera, mentioned_reference_assets, reference_asset_ids, reference_frame_ids`.
- Frame state: `active_revision_id` + `pending_request_id`; UI has Previous/Next revision
  + Lock frame image (locking prevents overwrite).
- Endpoints: storyboard-level `GET /api/storyboards/{id}/frame_generation_revisions`
  (whole board, observed 16KB) and frame-level variants; `status?request_id=`; `apply`.

## Prompt & reference system

- Prompt is rich text: **`@[handle](asset:{uuid})` mentions** resolve to library assets
  (characters/locations/products). Observed demo prompt:
  `Wide shot of @[kitchen](asset:a02f35f4-…) seen from the dim hall…` with
  `mentioned_reference_assets: [{asset_id, mention_handle}…]` (kitchen, sarah, product, box).
- Library assets carry detailed `alt` descriptions consumed as text references (doc 05).
- `reference_frame_ids` ⇒ frame-to-frame consistency ("Generate frames that stay consistent"
  lesson); `reference_asset_ids` ⇒ direct asset references; `use_source_image` ⇒ image-to-image.
- Frame stores the last used `generator_preferences {style, camera, prompt}` + `seed`.

## UI modes (observed in the frame editor)

- Tabs: **Canvas | Camera | Restyle** (two groups), plus **Sketch** ("Draw to sketch the
  layout") and **Auto** (build prompt from frame fields).
- `Start from: Blank canvas` (other start sources unobserved).
- `generation_mode: "canvas_create_text"` observed (text-to-image); other modes inferred
  from UI: refine/restyle, sketch-to-image, image-to-image.
- **Style** (observed value `"sketch"`; UI previews named `peacock/{doodle|sketch|krea}.jpg`
  — "krea" suggests krea.ai as another upstream model option, unverified) + **model**
  ("GPT Image 2.5 Flare") + **resolution** (`"0.5K"` observed; higher tiers unobserved) +
  **camera** (shot size from the Shot dropdown: wide shot, close up, low angle, …).

## Tokens & cost

- Team AI token balance (`/api/tokens/{team_id}`): Free = 8 one-time "free credits"
  (`included_free_image_tokens: 8`); recurring/topup split; per-plan `max_recurring_images`.
- Cost badge on the Generate button (1 observed). Deducted at POST.
- AI **credits** are a separate purchasable thing (`/checkout/credits`, `AiCouponId:
  "aicredits"`, `HasPurchasedCredits`).

## AI agent chat (separate from image gen)

- `POST /api/storyboards/{id}/agent_chat` and `POST /api/scripts/{id}/agent_chat` (static).
- Client slice `agentChatApi` (own RTK Query api, same `railsBaseQuery`) with
  `getAgentChatHistory` — a conversational assistant per content item with stored history.
- Team flags: `ai_text_assistant_enabled`, `ai_image_generator_enabled` (both true on Free).
- Feature `cast_detection` (available on Free) + `/api/imports/{id}/detect_cast` +
  `integrate_cast`: automatic character/cast identification on imports.

## Storage layout (peacock.boords.com)

- Generated: `/uploads/{team_id}/images/{uuid}-large.jpg` / `-small.jpg`
  (request `?context=canvas` for the editor canvas).
- Seeded examples: `/default-examples/{set}/{uuid}-small.jpg` (set `alder` = the demo
  storyboard's frames; `/default-examples/library/{uuid}-…` = demo reference assets).

## Open questions

- Full `generation_mode` / style / model / resolution option lists (only one of each observed).
- Whether "Auto" mode assembles the prompt server-side or client-side (the request carries
  the final prompt, so either is possible).
- `queue_position` semantics under load (always null in the run).
- Image-to-image / sketch input formats (file upload → which endpoint).
