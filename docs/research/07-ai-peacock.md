# 07 — AI image pipeline ("Peacock")

The most complete gap closed by live capture: a real generation was executed
(prompt filled + Generate clicked, 2026-12-02) and the full protocol observed.

## Headline finding (updated 2026-12-09)

**Peacock is the image-CDN + generation-orchestration layer of a multi-provider AI
stack.** The December 2 live run went `provider: "openai"` →
`resolved_model: "gpt-image-2.5-flare"` (the free plan's explicit provider), but the
bundle reveals the full 2026 stack: **fal.ai is the primary rendering backend** (Sketch/
Editorial/Cine HD/Natural/Dynamic/Anime/Doodle/Vector/Grain/Comic/Commercial styles all
map to fal models — nano-banana-2, flux/krea, juggernaut-flux, flux-lora, recraft/v3 —
with Boords' own style/character LoRAs in public S3), with **Gemini (Nano Banana 2)** and
**OpenAI (GPT Image 2.5 Flare free / Sunburst paid)** as customer-selectable alternatives,
and an automatic **"Specialist"** (fal) path that adds a shot-type-aware `camera` mode.
No proprietary model in the loop.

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

## The full 2026 generation stack (static — bundle `providerData`/`styleData`, 2026-12-09)

### Providers (`providerData`)

| Provider | value | selectable | latency | Free plan | modes | qualities | max input images |
|---|---|---|---|---|---|---|---|
| **Auto** (automatic routing) | `auto` | no (system) | — | ✓ | standard, reference, restyle | auto…max | 6 |
| **Gemini — "Nano Banana 2"** | `gemini` | yes | ~20s | ✓ | standard, reference, restyle | auto | 6 |
| **OpenAI — "GPT Image 2.5 Flare"** | `openai` | yes | ~30s | **yes** (`available_on_free_plan`) | standard, reference, restyle | auto…max | 16 |
| **OpenAI — "GPT Image 2.5 Sunburst"** | `openai_sunburst` (model `gpt-image-2.5-sunburst`) | yes | ~60s | no | standard, reference, restyle | auto…max | 16 |
| **"Specialist"** (fal.ai) | `fal` | no (automatic only) | — | — | standard, reference, restyle, **camera** | auto | 5 |

- All aspect ratios: `1:1, 4:5, 9:16, 4:3, 16:9, 1.85:1, 2.4:1` (same set on every provider).
- Quality scale: `auto, low, medium, high, xhigh, max` (Gemini/fal expose `auto` only —
  the backend picks).
- **Modes** (per-style `provider_compatibility`): `standard` (text→image), `reference`
  (reference-image guided), `restyle` (restyle an existing image), `camera` (fal/Specialist
  only — shot-type aware).
- The December 2 live run (`provider: "openai"` → `gpt-image-2.5-flare`) was the
  free-plan's explicit provider; "Auto"/"Specialist" route server-side — the "Specialist"
  label is Boords' name for its fal.ai-optimized path (character LoRAs, camera mode).

### Styles (`styleData` — 12 customer-selectable; complete)

| Label | value | upstream model | Notes |
|---|---|---|---|
| **Sketch** (default + fallback) | `sketch` | fal-ai/nano-banana-2 | "Generate traditional storyboard-style sketches."; monochrome output; 60 inference steps; huge negative prompt; legacy aliases `lino`, `line-art`, `lora-ink` |
| **Editorial** | `krea` | fal-ai/flux/krea | "Generate aesthetic photographic images."; legacy `lora-cinematic`, `cinematic` |
| **Cine HD** | `default` | rundiffusion-fal/juggernaut-flux/base | "…high-definition cinematic images with dynamic camera and composition."; legacy `juggernaut-pro` |
| **Natural** | `realistic` | fal-ai/flux-lora | "early 2010s snapshot photo captured with a phone and uploaded to facebook" LoRA; **character LoRA support**; legacy `photographic` |
| **Dynamic** | `storyboard` | fal-ai/flux-lora | "Stylised images with characterful people and scenes. Good for movement and action."; `FLUX_storyboard_sketch.safetensors`; character LoRA (actor scale 0.7) |
| **Anime** | `lora-anime` | fal-ai/flux-lora | Ghibli LoRA (`ghibli.safetensors` — "studio ghibli, anime style"); character LoRA |
| **Doodle** | `doodle` | fal-ai/recraft/v3 | param `vector_illustration/line_art`; "Simple vector-style images." |
| **Vector** | `vector` | fal-ai/recraft/v3 | param `vector_illustration`; "Clean vector illustration style with smooth lines and flat colors." |
| **Grain** | `grain` | fal-ai/recraft/v3 | param `digital_illustration/grain`; **color palette** |
| **Comic** | `comic-book` | fal-ai/recraft/v3 | param `digital_illustration`; **color palette** |
| **Commercial** | `commercial` | fal-ai/recraft/v3 | param `realistic_image/enterprise`; **color palette** |
| **Any** | `none` | fal-ai/nano-banana-2 | "Describe the look you want in your prompt, or use reference images to guide the style." (no style enforcement) |

- Style resolution algorithm (`resolveImageStyle`): requested value → `resolves_to`
  (retired styles redirect) → exact → `legacy_aliases` → fallback (Sketch); reasons
  `retired | current | legacy_alias | unknown | default`.
- **LoRAs are hosted in public S3**: `boords-loras.s3.us-east-1.amazonaws.com/`
  (`style-loras/FLUX.1-dev_AmateurSnapshotPhoto_v15_by-AI_Characters_fp16.safetensors`,
  `FLUX_storyboard_sketch.safetensors`, `ghibli.safetensors`).
- **Character consistency** = per-character LoRAs: styles with `has_character_lora`
  attach an actor LoRA per cast member (`actor_lora_scale`); this is what powers the
  per-frame **Cast** chips (Sarah/Alex/Sam/Leo on the demo board, color-coded) and the
  "Use in Shot" character flow ("1. Click 'Use in Shot' to add to the generator, 2. Add
  more characters if needed, 3. Describe your scene and how characters interact").

### generation_mode (POST values — complete)

```
canvas_create_text            prompt → image (observed live)
canvas_refine                 use_source_image=true (refine the current image)
canvas_create_marked_layout   annotated upload ("Layout marks override shot type")
```

### Shot type

**Free-form text, not a preset** (no preset array in the bundle): the "Shot" frame field
is AI-written (demo values: "Wide through doorway", "Insert", "Low angle", "Extreme
wide", "Over the shoulder", "Profile", "Top-down insert", "Through the window",
"Reverse angle"). Display: `Shot type: {value || "Auto"}`; consumed by the fal
`camera` mode.

### UI (2026 board — observed 2026-12-09)

The generator surfaced per-frame on the board: **⚡ Quick Generate ● {style}** bar at
the bottom of every frame card (chevron opens the full panel), plus per-card **Refine**
button, revision stepper (`< 1/1 >`), and **Lock frame image**. Frame cards show the
full AI field set: Voiceover (mic), Action (sparkle), **Shot** (camera chip), **Cast**
(person chips), Sound notes (headphones), **Super** (monitor — on-screen text field),
duration (clock).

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

## Open questions (2026-12-09)

- ~~Full generation_mode / style / model / resolution option lists~~ — **CLOSED** (this
  doc: complete `providerData` + `styleData` from the bundle; `generation_mode`
  derivation in code; shot type = free text).
- Whether "Auto" mode assembles the prompt server-side or client-side (the request carries
  the final prompt, so either is possible).
- `queue_position` semantics under load (always null in the run).
- Image-to-image / sketch input formats (file upload → which endpoint).
- Per-style resolution/quality defaults on the Auto path (bundle gives the scale; the
  routing decision is server-side).
