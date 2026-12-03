# 08 — Media, animatic, and exports

## Animatic (observed)

- **Route**: `/storyboards/{slug}/player/{frameIndex}` (the "Animatic" tab in the frame
  editor; mode is client state — a reload returns to the editor view).
- **Player**: client-side assembly of frame images (peacock thumbs/large) + per-frame
  `duration` (ms; demo frames 3500ms) + one audio track from
  `GET /storyboards/{id}/audio.json` (observed `null` — the demo frames have no voiceovers).
- **Audio**: `BoordsConfig.mediaLambdaAudioEnabled: true` ⇒ voiceover audio is rendered by an
  AWS Lambda (server-side TTS). The Lambda request/response protocol was **not observed**
  (requires entering voiceover text + triggering a render — open gap, doc 10).
- **Video export** (`mp4`): plan-gated to Studio (`mp4: false` on Free).
  `image.mux.com` served 6 preview/sample video requests at idle.

## Cloudinary (direct browser uploads)

`window.BoordsConfig`: `CloudinaryKey: "119876674577917"` (cloud id),
`CloudinaryJsUploadPreset: "vguc8erz"` (unsigned preset), `CloudinaryJsFolder: "hiwnseuoy"`.
Standard Cloudinary browser SDK flow (unsigned ⇒ public-by-design, not a secret).

## Mux (video playback)

- Frame/imported video: `playbackId` + `thumbnailTime: {poster_seconds}`,
  `streamType: "on-demand"` (player props observed in the bundle).
- Client validates **signed tokens**: error strings — "The {Mux}-token provided is invalid",
  "Specified playback ID: {playbackId} and the playback ID encoded in the {Mux}-token: {…}"
  ⇒ MuxData-style signed playback ids issued by the Rails backend.

## Filestack

Media picker for image/video import (vendor bundle `filestack.esm-*.js`;
`getFilestackApiKey()`). `videoImportDropZone` chunk = the video import flow.

## Exports

| Format | Evidence | Notes |
|---|---|---|
| PDF | `exportProjectPDFs` chunk; `/storyboards/{slug}/export-pdf` route; `pdf_cover.json`, `pdf_footer_logo.json(+version/restore)`, `coverpages/{id}.json` | Server-side rendering with customizable cover + footer logo (branding = Studio feature; `hide_watermarks` = Studio) |
| PPTX | `renderPresentation` + `renderPresentationPptx` chunks | OOXML (`ppt/charts/*.xml` handling) |
| XLSX | `ExportSpreadsheet` + exceljs chunk | shot-list spreadsheets |
| DOCX | `ExportScript` chunk | script export (`word/header*.xml`, `word/footer*.xml`) |
| Zip | jszip | batch packaging |
| Frame image | `GET /storyboards/{id}/frames/{frameId}/download` | per-frame |
| Animatic audio/video | `…/animatic/download`, `…/download` | `mp4` plan-gated |
| Watermark | `preview-watermark` chunk; `hide_watermarks` feature (Studio) | exports carry watermark on Free |

Bulk export = Studio feature (`bulk_export`).

## Other media notes

- Demo frame `layer_data: "{}"` — the layer model (image + annotations + text overlays)
  exists but is empty on the demo; annotation tooling = `AnnotationToolEngine` chunk.
- `duration` per frame drives the animatic timeline; `frame_timeline_edit` is a Studio feature.
