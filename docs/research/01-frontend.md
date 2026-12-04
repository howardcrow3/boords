# 01 — Frontend application

## Stack (observed/static)

- **Build**: Vite. Entry `reactapp-*.js` (~1.9MB) + `componentRequires-*.js` (~3.9MB vendor
  bundle) + feature chunks (lazy, `__vitePreload`). Served from `vite-assets.boords.com/vite/assets/`.
- **Framework**: React (JSX/`jsx` calls in bundles). State: **Redux Toolkit + RTK Query**.
  - Main API slice: `railsApi` — `createApi({ baseQuery: railsBaseQuery })`,
    `railsBaseQuery = withErrorHandling(fetchBaseQuery({ baseUrl: "/api", prepareHeaders … }))`.
    `prepareHeaders` sets **`X-API-KEY`** from `getState().config.AuthenticationToken`
    (fallback `window.BoordsConfig.AuthenticationToken`).
  - Slice tag types observed: `ActivityLog`, `FrameAssets`/`ImageAssets`/`FrameInfo`
    (`keepUnusedDataFor: 120`), `ShareRecipients`, a 3600s-cached config slice,
    `agentChatApi` (separate slice, same baseQuery).
- **UI**: Tailwind (custom `brand-*` color tokens, dark theme with `light/dark/auto` stored in
  localStorage `theme`), headlessui tabs/dialogs, custom "Blackbird" fonts via webfontloader.
- **Canvas/editor**: fabric.js (frame editor), GSAP TweenLite, AnnotationToolEngine
  (frame annotations), SketchPicker (colors).
- **Collab**: Yjs (`Y.Doc`) — bundled in the vendor chunk; used with the Heroku collab WS
  for **script** collaboration (error string: `COLLAB_WS_URL must be set for production
  script collaboration`).
- **Exports**: jspdf, exceljs, jszip, html2canvas, marked + DOMPurify (markdown),
  OOXML parsing for import (`word/*.xml`, `xl/*.xml`, `ppt/charts/*.xml`).
- **Monitoring**: New Relic browser agent (loaded from js-agent.newrelic.com) + Rollbar
  (bundled, ~400 references).
- **Misc**: Filestack (media picker), browser-update.org (compatibility banner),
  webfontloader, PostHog (EU), Intercom, Canny widgets.

## SPA route table (static — React Router paths in the entry)

| Route | View |
|---|---|
| `/` | Dashboard ("Project Dashboard · Boords") |
| `/storyboards/{slug}` | Storyboard board view |
| `/storyboards/{slug}/editor/{frameIndex}` | Frame editor (AI panel, canvas) |
| `/storyboards/{slug}/focus/{frameIndex}` | Focus mode |
| `/storyboards/{slug}/player/{frameIndex}` | **Animatic player** |
| `/storyboards/{slug}/export-pdf` | PDF export flow |
| `/storyboards/new` | New storyboard |
| `/scripts/{slug}/` | Script editor |
| `/projects/new` | New project |
| `/teams/join?token={invite_token}` | Team join |
| `/templates/{hashid}` | Template |
| `/library/{id}` , `/library/{id}/playground` | Asset library + playground |
| `/checkout/{plan_name}` , `/checkout/{plan_name}/{frequency}`, `/checkout/credits`, `/checkout/hosted` | Billing |
| `/settings/team/{id}` , `/settings/team/{id}/manage` | Team settings |
| `/p/{project_slug}` | Project share page (→ `/login` when sharing disabled; observed) |
| `/s/{short_slug}` | **Public storyboard review — grid** (no auth; observed rendering) |
| `/s/{short_slug}/frame/{n}` | Public review — frame zoom (observed: frame editor view for guests, "Made with" badge, comments visible) |
| `/s/{short_slug}/player/{n}` | Public review — animatic |
| `/sc/{share_slug}` , `/b/{share_slug}` | Public script/short links |
| `/login` | Sign-in (email/password + **Google OAuth**; observed) |
| `/billing/stripe` | Stripe-hosted billing (full page) |
| `/activity/{hashid}`, `/archive/{hashid}`, `/characters/{hashid}`, `/people/{hashid}` | Misc views |
| `/admin/{model}s/{id}`, `/admin/starters/{slug}`, `/admin/subscription/{userId}`, `/admin/team_memberships/{id}` | **Internal admin panel (shipped in the bundle)** |

## Frame editor UI (observed — the AI workspace)

Top bar: `Editor | Animatic` mode tabs (client-side state; animatic = `/player/{n}` route),
`Share`. Left: shot list (frame thumbnails + shot-size/cast labels). Right AI panel (tabs:
**Generate | Elements**):
- Prompt: rich-text input, placeholder `Describe image or add references with "@"`
  (mentions resolve to library assets — `@[handle](asset:{uuid})`).
- Mode controls: **Canvas | Camera | Restyle** (two groups), `Start from: Blank canvas`,
  **Sketch** ("Draw to sketch the layout"), **Auto**.
- Model selector: **"GPT Image 2.5 Flare"** (serves `resolved_model: gpt-image-2.5-flare`,
  `provider: openai` — see 07).
- **Generate** button with cost badge (tokens; 1 observed) — `aria-label="Generate Image"` on
  the board-level shortcut.
Board-level per-frame actions: `Refine`, `Previous revision` / `Next revision`,
`Lock frame image`, `Select all (⌘+a)`, `Delete`, `Open sidebar`.
Frame status shown inline (e.g. `In review`). Lesson pills (tours): e.g.
"Generate frames that stay consistent · 1:01" (`data-lesson-pill="consistent-frames"`).

## Bundle inventory

All 35 chunks (entry, vendor, and lazy) with sizes and re-fetch URLs:
[`evidence/js-bundle-inventory.md`](../../evidence/js-bundle-inventory.md).
Key feature chunks: `FrameEditorEngine`, `AnnotationToolEngine`, `Shotlist`, `LessonDialog`,
`ExportScript` (docx), `ExportSpreadsheet` (xlsx), `renderPresentation`/`renderPresentationPptx`
(pptx), `exportProjectPDFs`, `preview-watermark`, `videoImportDropZone`, `SketchPicker`.
