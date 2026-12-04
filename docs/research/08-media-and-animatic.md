# 08 — Media, animatic, and exports

## Animatic (observed)

- **Route**: `/storyboards/{slug}/player/{frameIndex}` (the "Animatic" tab in the frame
  editor; mode is client state — a reload returns to the editor view).
- **Player**: client-side assembly of frame images (peacock thumbs/large) + per-frame
  `duration` (ms; demo frames 3500ms) + one audio track from
  `GET /storyboards/{id}/audio.json` (observed `null` — the demo frames have no voiceovers).
- **Animatic audio = user upload** (static, player i18n — "Sound file" panel):
  WAV / MP3 / M4a / Aiff, **max 20MB, max 13 minutes** ("Audio files must be 13 minutes or
  shorter."). Server processing: "Processing sound file…" (Lambda —
  `mediaLambdaAudioEnabled: true`), with Cancel / "Restart processing" / Replace. The
  animatic timeline then follows the uploaded file length: "Animatic duration will be set by
  the length of the sound file on upload. Current frame timings will be stretched to fit the
  new duration." A mismatch between audio length and frame timings triggers a
  "Head's up!" modal with a "redistribute the frames" fix (deletes custom timing, distributes
  evenly).
- **Player settings** (static): show thumbnails in timeline, **ripple edit mode**, loop
  playback, **subtitles** (with "Subtitle source" — voiceover text), total-duration override
  (locked while an audio file sets it), per-frame duration redistribution.
- **MP4 export** (`mp4` feature; plan-gated — Free shows "Upgrade for MP4 downloads…
  Professional plan"): server-side render flow in the Animatic panel of the Export
  dropdown — "Rendering your MP4…" with **Cancel render**, "Made changes? → Start a new
  render" (regeneration), download link appears in-panel, "created <fromNow>" timestamp on
  past renders.
- **Camera movement overlays** (static, frame editor canvas): zoom in / zoom out / tilt up /
  tilt down / pan right / pan left — per-frame "transitions" ("Camera moves") composited
  during playback; stored on the frame (layer_data/annotation layer, unobserved in payload —
  demo frames empty).
- `image.mux.com` served 6 preview/sample video requests at idle (sample-asset playback).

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

## The Export dropdown (board toolbar)

`Export` button (aria-label `Export`, header toolbar) opens a **220px multi-panel drawer**
(`useChevron`, `defaultPanel: "index"`) with 8 targets, 3 groups:

| Target | Flow | Gating |
|---|---|---|
| **PDF** | opens the `storyboardExport` modal (route `/storyboards/{slug}/export-pdf`, or **Cmd+S / Cmd+P**, or `#export` hash) | available on Free (watermarked) |
| **Slides** | opens the `presentationExport` modal (PowerPoint / Images formats) | PPTX paid-only; Images ZIP available on Free |
| **Animatic** | sub-panel: MP4 render (server-side) | `mp4` plan-gated (Studio/Pro) |
| **Images** | sub-panel: ZIP of per-slide PNGs (server-side job) | `bulk_export` (paid) |
| **After Effects** | sub-panel: AE project (server-side job) | `bulk_export` (paid) |
| **Premiere / Resolve** | sub-panel: XML timeline (server-side job) | `bulk_export` (paid) |
| **Script** | sub-panel: script DOCX (lazy chunk `ExportScript-*.js`) | `bulk_export` (paid) |
| **Google Sheets** | sub-panel: XLSX (lazy chunk `ExportSpreadsheet-*.js`, exceljs) | `bulk_export` (paid) |

## PDF export — **client-side** (observed end-to-end)

An actual PDF was generated and downloaded in the capture (2026-12-03). Protocol:

1. Open modal (route/Cmd+S/Cmd+P). Modal fetches:
   `GET /coverpages/{storyboard_id}.json` (cover model), `GET /storyboards/{id}/pdf_cover.json`,
   `GET /storyboards/{id}/pdf_footer_logo.json` — and `PUT /coverpages/{id}.json` on state
   change (cover/logo/theme persistence).
2. Modal = 3 tabs **Front cover | Content | Back cover** + controls: **Appearance** (layout
   "Three up", aspect (Widescreen…), Image size %, Background color, Text color, Font),
   **FRAMES**, **FOOTER**, **LANGUAGE**, **Remove watermarks** (locked on Free).
   Front-cover options: "Use PDF cover builder" (theme colors + footer text =
   `storyboard.document_secondary_info`), "Use custom front cover" (upload a bespoke PDF —
   `ExportPdfBespokeUploader`, per-type "Processing upload… / Cancel this upload"),
   "No front cover". Back cover likewise.
3. Click **Export** → **zero network requests** (verified in capture): the PDF is assembled
   in-browser (jspdf + html2canvas — both bundled) from the frame images + fields + cover.
   ~"Generating your PDF…" state, then "5 pages" ready (12 frames @ three-up).
4. Download: blob URL anchored as `<a download>` — file lands in the OS downloads folder with
   the canonical name **`{DocumentName}_{vN}.pdf`** (observed:
   `Alder_Left_on_the_worktop_(Demo)_v1.pdf`, 8,972,085 bytes, PDF 1.7).
5. **Free-plan watermark (observed in the rendered PDF)**: the default cover page carries a
   diagonal tiled **"Boords.com • Free Version"** watermark + centered BOORDS logo + the
   title bottom-left ("Alder: Left on the worktop (Demo) V1"). Content pages are
   rasterized (no extractable text layer).
6. Troubleshooting UI: "PDF Looking Strange?" + "We're just creating your PDF for you. A
   download link will appear here when it's ready"; pre-flight contrast warnings
   ("Frame N contains text colours that may be hard to read…").

Cover model shape (from `coverpages/{id}.json` consumers): `{ cover: {storyboard,
theme: {logo_url, logo_is_processing, background_color, foreground_color}, url,
file_name, is_processing}, endslate: {…same, back cover} }` (+ `preview_logo_url`).

## Slides export — modal with two engines

`presentationExport` modal: format tabs **PowerPoint** ("Editable text and images that open
in PowerPoint, Keynote and Google Slides" — *locked on Free*: "Available on paid plans",
CTA "Upgrade for PowerPoint") and **Images** ("One PNG image per slide"). Same Appearance /
FRAMES / FOOTER / LANGUAGE control set as the PDF modal.

- **Images (Free)**: client-side — the capture showed it fetch every frame's **large**
  peacock image (`?keep=true&crossorigin` / `?crossorigin20=true`), create one blob per
  slide, then spin a "Generating your zip file…" client job (progress:
  "Adding frame {done} of {total}" → "Packing your ZIP file"). (In the demo capture the
  client job stalled in a backgrounded tab — canvas throttling; the engine is client-side
  either way: no API job was issued.)
- **PowerPoint (paid)**: client render chunks `renderPresentation` /
  `renderPresentationPptx` (pptxgenjs-class OOXML), "Editable PowerPoint" badge; the zip
  variant exports one PNG per slide. Front/back cover options like PDF.
  "Slide exports aren't available on the Free plan."

## Direct-download job API (server-side; Images / AE / Premiere panels)

The dropdown sub-panels (Images, After Effects, Premiere / Resolve — all paid,
`bulk_export`-gated) share one **server-side render pipeline** (static, full client logic
captured):

```
1. START    GET /storyboards/{short_slug}/download?delivery=direct[&project={type}]
             headers: X-API-KEY, Accept: application/json
             → { data: { id: {jobId}, attributes: { email } } }
             project = after_effects | premiere_resolve | (absent = images)
2. POLL     GET /storyboards/{short_slug}/download/{jobId}
             → { data: { attributes: { status, url, filename, frames_done, frames_total } } }
             client polls every 2s (<30s in) then 5s; aborts on 404/403
             status "completed" + url → auto-download (anchor click on the URL)
             status "failed" → falls back to email delivery
3. CANCEL   DELETE /storyboards/{short_slug}/download/{jobId}   (X-CSRF-Token)
4. EMAIL    POST /storyboards/{short_slug}/download/{jobId}/email   (keepalive)
             "It downloads as soon as it's ready, or we can email the link to {email}
              instead. The link works for 24 hours."
             Auto-fires if the page is hidden/closed mid-job (pagehide + keepalive) or if
             the job exceeds 600s (client then shows "We'll email you the link").
Progress UI: "Starting…" → "Adding frame {done+1} of {total}" (bar 9%→95%) →
"Preparing your ZIP file" → "Your ZIP file is ready" / "Check your downloads folder".
Duplicate-label warning: "Some frames in this storyboard have identical labels…"
Filenames: optional "Use 'Label' as filename" (`storyboard.use_frame_labels_as_filenames`).
```

Deliverables:
- **Images ZIP** — one PNG per slide (aspect/layout from Appearance controls).
- **After Effects** — "Get your animatic as an After Effects comp, with frame timings and
  sound. No plugin needed." (unzip → File ▸ Scripts ▸ Run Script File).
- **Premiere / Resolve** — "…Premiere Pro or DaVinci Resolve timeline, with frame timings
  and sound." (unzip → import .xml; point the editor at the unzipped folder for media).

## Other export formats

| Format | Engine | Notes |
|---|---|---|
| **Script DOCX** | client (lazy `ExportScript` chunk; OOXML wordparts) | "Get voiceover, action, and a word count in one handy file." Script-editor export offers PDF / Word (busy "Preparing Word document…") / Markdown / Plain text |
| **XLSX (Google Sheets)** | client (exceljs, `ExportSpreadsheet` chunk) | "Get your storyboard images and text as a Google Sheets-compatible spreadsheet." Options: include frame images, include comments |
| **Frame image** | `GET /storyboards/{id}/frames/{frameId}/download` | per-frame |
| **Animatic MP4** | server render (see Animatic section) | `mp4` plan-gated |
| **Dashboard multi-select** | "Download as PDF" for selected storyboards (project-scoped) | bulk PDF |

Bulk export (all of the sub-panel formats) = paid feature `bulk_export`. Watermark removal
= paid `hide_watermarks` (Free exports carry "Boords.com • Free Version" / "Made with
Boords" branding; public review page shows "Made with" — observed in guest capture).

## Other media notes

- Demo frame `layer_data: "{}"` — the layer model (image + annotations + text overlays)
  exists but is empty on the demo; annotation tooling = `AnnotationToolEngine` chunk.
- `duration` per frame drives the animatic timeline; `frame_timeline_edit` is a Studio feature.
