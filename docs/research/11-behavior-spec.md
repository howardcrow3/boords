# 11 — Behavior spec (every UI surface)

A surface-by-surface specification of what Boords' UI does, not what it calls over the
wire (that is docs 03/04). Derived from four evidence classes:

- **(O)** observed live in the demo workspace (2026-12-02 → 06) via the app itself
- **(S)** static: strings, logic, and constants extracted from the public JS bundles
  (`reactapp-*` entry chunk, `componentRequires-*`, 38 assets — inventory in
  `evidence/js-bundle-inventory.md`). The `en` i18n dictionary (34 sections, 1,036 leaf
  strings) was extracted in full — it is the authoritative catalog of every label,
  tooltip, empty state, and error message (raw file: `evidence/boords-i18n-en.json`)
- **(I)** inferred from code reading where not directly observed
- **(C)** confirmed in an exported/captured artifact

Reading format per surface: **Purpose · Entry · Elements · Behavior · States · Gating ·
Evidence tag**.

## 1. Cross-cutting behaviors

### 1.1 Error model (S, complete)

Every failed request maps HTTP status → user message, and verb → message prefix
(`errorHandling` section):

| Status | Message |
|---|---|
| 0 | "Please check your internet connection." |
| 401 | "Try to log in again" |
| 403 | "You may not have access" |
| 408 | "The request took too long to complete, {service} may be having some server issues." |
| 422 | "The data you supplied might not be valid" |
| 500 / 503 / 520 / 525 | "{service} may be having some server issues." |
| (CDN) | "Your request was blocked by a security check. Please wait a few minutes before reloading the page…" |

Verb prefix: GET → "Sorry, we could not complete your request"; POST/PUT/PATCH/DELETE →
"Sorry, we could not save your changes". Footer on all: "Please try again later, or
contact us if the problem persists".

Upload/validation shared errors: unsupported file type ("File type "{fileType}" is not
supported. Please upload {formats}."), size exceeded ("Files must be {maxSize} or
smaller…"), paste over field max ("Could not paste because it would exceed the maximum
length of {maxLength} characters."), realtime degradation ("Not all realtime
collaboration features are available… You will need to refresh…"), generic
"Something went wrong. We've been notified and are looking into it. Please try again."

Full-screen error states (`fullScreenErrors`, 19 strings): app-load failure, CDN
challenge, "Please check these, reload the page" + Go to Dashboard / Go to Status Page
boords.com status link.

### 1.2 Loading & counter vocabulary (S, complete)

Loaders: "Loading…" (generic), "Loading options…", "Loading storyboards…", "Loading
checkout…", "Loading comments…", "Loading frames…", "Loading assets…".

Counters (pluralized with `{{count}}`): "No comments" / "1 comment" / "N comments",
"Frame {number}", "1 reply / N replies", "1 frame selected / N frames selected", "1
unsaved frame / N unsaved frames".

### 1.3 Plan gating — the one UI pattern (O + S, complete)

Every paid feature has the same shape, in four tiers of escalation:

1. **Badge** — small "Pro"/"Solo"/"Team" pill on the control (e.g. passphrase toggle
   in Share, "Solo" badge; plan tag colors include "Professional Trial" and "Workflow")
2. **Locked state** — control renders but is disabled/locked with an upgrade CTA
   ("Upgrade for PowerPoint", "Upgrade for MP4 downloads…", "Available on paid plans",
   "Remove watermarks" locked on Free, "Upgrade to Professional plan")
3. **Tooltip** — hover: "Not available on your current plan"
4. **Lockout modal** — full modal with pricing: `freeLockout`, `pastDueLockout`,
   `paymentLockout`, `paymentPaused`, `sunsetLockout`, `expiredTrialLockout`,
   `limitReached`, `frame_limit` (each has its own copy in `modals.*`)

Permission (non-plan) warnings: "Sorry, you don't have permission to rename or archive
this project. Please contact a Team admin"; storyboard password protection → "Upgrade
Required".

### 1.4 App version check (S)

`GET /_version` on load; on newer build: "Boords update ready — Get the latest features
& fixes." modal [Update / Dismiss] (button animates to "Updating…").

### 1.5 Keyboard shortcuts (S — Mousetrap bindings; O for Cmd+S/P)

| Keys | Action | Surface |
|---|---|---|
| `Cmd+S` / `Cmd+P` | Open PDF export modal | board |
| `Cmd+A` | Select all (frame canvas) | frame editor |
| `Cmd+Shift+A` | Deselect all | frame editor |
| `Cmd+Backspace` / `Cmd+Del` | Delete selection | frame editor |
| `Cmd+D` | Duplicate (single selection) | frame editor |
| `B` / `E` / `V` / `T` / `S` | Draw / Eraser / Select / Text / Shapes modes | frame editor |
| `O` / `R` / `A` | Circle / Rectangle / Arrow shape | frame editor |
| `Opt+Shift+0` | Toggle onion skin | frame editor |

### 1.6 Learn system (S + partial O)

- **Lesson pills**: inline circular pills next to features (`data-lesson-pill={slug}`),
  lazy-load `LessonDialog-*.js` on hover/focus. Pills carry `watched` state ("✓"
  variant), grouped into `Level {n}` by `group_key`, count "N lessons". Copy: "Every
  lesson lives in Help › Learn Boords".
- Lessons come from a server fetch (client-audience-scoped); watched state persists per
  lesson slug (localStorage `wizard_sidebar_opened` tracks the onboarding wizard).
- External: `https://boords.com/learn` (tutorials), `https://boords.com/docs` (help).

### 1.7 Realtime UX (O + S)

8 Pusher channel families (doc 06). Degraded-mode message in §1.1. Storyboard content,
comments, and version bumps invalidate and re-fetch on channel events (observed re-fetch
patterns in captures; guest page re-fetches `/s/{permaslug}.json` on invalidation).

### 1.8 Local persistence (S)

`localStorage` keys: `selectedTeamId`, `media-chrome-pref-muted`,
`media-chrome-pref-subtitles-lang`, `media-chrome-pref-volume`, `lastSeenSurveyDate`,
`wizard_sidebar_opened`, `fslightbox-types` (lightbox plugin), `debug`, `test`.
Server-side preferences live on the user (e.g. theme, logo toggle) and on the
storyboard (settings in §7.3).

---

## 2. Auth surfaces

### 2.1 Login (O + S)

**Purpose** sign in. **Entry** `/login` (landing for unauthenticated hits on
auth-required routes — observed via `/p/{slug}` redirect).
**Elements** heading "Welcome Back"; Email + Password fields; "Keep me signed in"
checkbox; "Forgot password?" link; primary "Sign in with email"; divider "or";
"Sign in with Google" (OAuth button); "New to Boords? Sign up here" footer.
**Behavior** email/password → Rails cookie session; Google → OAuth exchange (S:
`googleHelp` copy implies the Google account flow; observed button only); failed
credentials → 422-class message per §1.1.

### 2.2 Signup (S + partial O — page not opened, full copy in bundle)

**Purpose** create account. **Entry** `/signup`.
**Elements** Full name, Email, Password; terms checkbox ("I agree to the Terms of
Service"); marketing opt-in ("I agree to receive news and product updates");
"Create account".
**Behavior**
- Terms not accepted → confirm dialog "Review Terms to Sign Up" [Complete signup →]
  with error "Please agree to the terms".
- Email already registered → "Email has already been taken".
- After signup → email-confirmation gate: "Check your email — We've sent a
  confirmation link to {email}. Please click the link…" [Send email again] (+
  "Sign out" if wrong email). `GET /resend_confirmation`.
- Then onboarding (§2.3). Funnel constant `signups = 5014`.

### 2.3 Onboarding (S)

Five steps after signup (i18n `enOnboarding` + step components):
1. **Name Your Workspace** — team name + **branded subdomain** ("Enter your Company or
   team name to access Boords on a secure, branded URL… Preview: {name}.boords.com",
   placeholder "Pixar")
2. **role** quiz — producer / elearning / filmmaker / student / other
3. **jtbd** multi-choice — plan a video project / collaborate / present / feedback /
   animatics / sketch
4. **invite** — add teammates (invite form, §10.2)
5. **start_with** — from scratch / template / script import

### 2.4 Password flows & account deletion (S)

- **Reset**: "Reset your password" form [Send Reset Instructions]
- **Change**: new + confirm, "Password updated" on success
- **Delete account** (destructive, in account settings): variant by auth type —
  - email: "Enter your current password to confirm."
  - email+2FA: "…current password and two-factor code to confirm." (2FA field present)
  - Google: "Because you sign in with Google, we'll email you a link…"
  - confirmation link: "We've sent a confirmation link to {email}. The link works for
    one hour." "This cannot be undone."

---

## 3. Dashboard (O — re-captured 2026-12-09; the app was redesigned since Dec 2–3)

**Purpose** team/project overview. **Title** "Project Dashboard" (S).
**Entry** home after login; `/` route.

**Left rail** (O): team switcher (H avatar, "Switch to Howard Crow Team"), nav:
**Home · Assets · Activity · Team · Archive**; bottom: pointer/help icons,
"What's new?" trigger, avatar (account menu, §10). Team-level views:
- `Home` — `/` (below)
- `Assets` — `/library/{teamHashid}` ("Asset Library — Images shared across your
  team's projects.") tabs **Playground | Library** (Playground requires
  `team.ai_image_generator_enabled`); Library: "All images {n}", **FOLDERS** with
  defaults **Props / Locations / Characters / Unfiled** + "New folder", "Filter images
  by name or tag", sort "Date created"
- `Activity` — `/activity/{teamHashid}` ("Team Activity — View activity history for
  this team."; 30-day default window; events like "Howard Crow created Untitled Script
  in Demo Project — November 28, 2026 at 11:53:49 PM"; API `GET /api/teams/{id}/events`)
- `Team` — `/people/{teamHashid}` ("ACTIVE TEAM MEMBERS (1) • SEATS USED (1/5)";
  "Invite via link" + user-type dropdown ("Full access") + [Invite]; member rows with
  role ("Owner"))
- `Archive` — `/archive/{teamHashid}` ("You are viewing archived items. Please restore
  them to edit."; empty: "Archived content will appear here — Archiving projects,
  storyboards, and scripts helps keep your workspace clean.")

**Home page** (O):
- **Projects panel** — "PROJECTS" header, "Select projects", Sort, Filter chips
  ("Demo Project"); project row: "Demo Project — Active 6d ago" + "New project";
  draggable reorder (i18n "Drag this to reorder projects")
- **Item table** — "Search workspace ⌘K", [New], "All {n}" with type counts
  ("2 Storyboards · 1 Scripts"), **view modes: Grid | Board | List** (Board = new
  single-table view: "sortable, resizable columns and a Comments column"), "0 items
  selected" bulk bar
- Item cards (grid): name, type · project, "**Active {n} ago**" (last-active, not
  last-saved — the Dec 2026 update), comment count ("7 comments" / "No comments"),
  status pill ("In review" / "Draft")
- **New updates panel** (O): "0 of 3 watched" — Overview 0:34 / Generating 0:32 /
  Client review 1:01 (embedded lesson videos); per-feature "New" badges with
  first-use popovers ("Learn more")
- **What's new banner** (O, current): "Last active sort and a flexible List view —
  Projects, storyboards and scripts now sort by when they were last active, not last
  saved… — Included in your plan — Learn more" (dismissable)
- Plan banner on Free: "Plan video projects from script to sign-off → [Compare Plans]"
- Notifications toasts: "Project archived", "Project name saved"

**Behavior** project rename/archive require team-admin (else §1.3 warning); project
deletion → archive modal (`modals.archive`). Templates are a **Team-view** (SPA-internal
route `/templates` — server 404 on hard navigation; same for `/characters`): "Storyboard
Templates — Build reusable templates to streamline your storyboarding workflow.";
7 team templates with spec chips (doc 13 §1); "Upgrade Required — Use Storyboard
Templates — Upgrade to **Team**" on Free.

---

## 4. New storyboard (O + S)

**Entry** dashboard button, project view, or template. **Modal** `modals.new_storyboard`
(+ `new_project`).
**Elements** name, project select, aspect ratio (7 options: Portrait 9:16, Landscape
16:9, Square 1:1, Social 4:5, TV 4:3, Widescreen 1.85:1, Anamorphic 2.40:1), starting
content (blank / template / from script).
**Behavior** creates storyboard (numeric id + short slug `oom8p1`-class + permaslug);
new boards get default `frame_fields` (Label/Reference, Voiceover, Action, Notes) and
`review_needed` initial status class. Free plan: board/frame **limits** apply
(`modals.frame_limit` / `limitReached` copy; `isStoryboardSubjectToFreePlanLimits`
checks `freeloader`/`isProfessionalFree` states — S).

---

## 5. Storyboard board (O — primary capture surface)

**Purpose** the main editor. **Entry** `/storyboards/{slug}/`.

### 5.1 Header toolbar (O — re-captured 2026-12-09)

Breadcrumb "Team / Project / Storyboards". Left: document name + version chip ("v1") +
status pill ("In review ▾" — `Change storyboard status:` menu) + total duration
("0:32 Duration"). Right: ⋮ ("Storyboard options"), notification bell
("Inbox and email notifications are on"), people, **[Export]**, **[Edit | Review]**
view-mode toggle.
Second toolbar: **[⊞ Storyboard | ☰ Shot list]** view toggle, zoom slider (– ● –),
frame tools (right-aligned: add-frame, delete, expand, layout).
Legacy tab note: the Editor/Animatic `role=tablist` (animatic as a tab, doc 08) is
superseded in the current UI by the **Edit | Review** modes + **Storyboard | Shot list**
views (animatic access still available — route `…/player/{n}`).

### 5.2 Frame canvas (O — re-captured 2026-12-09; redesigned)

Frame grid (zoomable; 6-up at default on demo). Each frame card (top→bottom):
1. **Image** (AI-generated; green dot top-right = AI-made, blue dot = other state;
   comment badge bottom-left "2 +"; per-frame ⋮ menu top-right)
2. **⚡ Refine** button + revision stepper (`< {n}/{total} >`) + lock icon
   ("Lock frame image")
3. **{number} {Label}** (e.g. "1 Box on the island")
4. **Field stack** (per active `frame_fields`, with icons): 🎤 Voiceover, ✨ Action,
   📷 **Shot** (type chip — free text, AI-written, colored), 👤 **Cast** (per-character
   chips, color-coded: Sarah green / Alex orange / Sam blue / Leo purple),
   🎧 Sound notes, 🖥 **Super** (on-screen text), ⏱ duration ("0:02.50")
5. **⚡ Quick Generate ● {style}** bar (chevron opens the per-frame generator panel;
   style chip shows the current style, e.g. "Sketch")
- Selection bar (O): "Select all (⌘ + a)", "Delete (select a frame to delete it)",
  "Open sidebar"; "N frames selected" / "N unsaved frames" indicators
- **Shot list view** — same frames as a dense list (the Dec 2026 update's "Board"
  table concept at storyboard level)
- Empty board: "Add Blank Frames" call-to-action + "see what's possible" (bundle:
  `addBlankFrames` / `seeWhatsPossible` buttons)
- Contrast pre-flight (S, export): "Frame N contains text colours that may be hard to
  read…"
- Status colors from the team status list (doc 13 §5); per-frame "Change status"

### 5.3 Right sidebar tabs (O + S)

1. **Settings** — §7.3
2. **Comments** — thread list; per-frame + storyboard-wide threads; "2 COMMENTS"
   style badges; enable/disable per §7.4
3. **Activity** — activity feed ("Storyboard Activity"; "Activity — only available on
   storyboards created after {date}" for old boards; "No activities to display",
   "Load more…"; script variant "Script Activity")

---

## 6. Frame editor (O + S)

**Purpose** edit one frame. **Entry** frame card click → `/storyboards/{slug}/frame/{n}`
class route (client state). Tab name "Editor".

### 6.1 Canvas (O)

Image background (peacock CDN), free drawing layers (draw/eraser/shape/text/arrow),
**layer model** (flattening is explicit: "This will flatten all layers into a single
image. Drawings and text will no longer be editable." — image-crop dialog), onion skin,
canvas flip H/V, resize & crop.

**Toolbar modes** (S, complete): Draw (B), Eraser (E), Select objects (V), Text (T),
Shapes (S) — shape palette: Circle (O), Rectangle (R), Triangle, Arrow (A), Line,
Hexagon. Per-selection: align (center/horizontal/vertical/top/bottom), arrangement
(lay-out align L/C/M/R/T/B), text align L/C/R, send forward / send backward, delete.
Background: fill (colorPicker), "Remove background image", "Clear frame (hold shift to
remove background image)".
**Stock images** — "Stock images" panel (S; `image.mux.com` sample assets observed).

### 6.2 Frame fields panel (O + S)

The frame's text fields = `frame_fields` array (id, label, icon, isEnabled): default
Label (no icon), Voiceover (mic icon, "Voiceover/Sound Notes"), Action ("action" icon),
Notes. Custom fields: "New field" input (`newFieldInputPlaceholder`), rename, enable/
disable (hidden fields: "This field is hidden because of the storyboard settings").
Field values persist as **denormalized columns** on the frame row (O: `reference`,
`voiceover`, `direction` in payloads) + `field_data`. Save states: "Saving frame…" →
"Frame {{frameName}} has been saved!" (toast). Errors: "Unable to save frame text!",
"Error fetching storyboard".

### 6.3 AI image generator (O — live run captured)

Inline panel in the editor (`generator_view` storyboard setting enables it; "Enables
the inline image generator for this storyboard.").
**Elements** prompt textarea, "use source image" toggle, generation mode
(`canvas_create_text` observed; full list open), style picker, resolution picker
("0.5K" observed; list open), token cost display.
**Behavior (O, full cycle)**
1. Submit → `POST /api/frames/{frame_id}/frame_generation_revisions` → `gc:{uuid}`
   request id; token deducted immediately (8→7)
2. Polling `…/status?request_id=gc:…` (provider `openai`, resolved model
   `gpt-image-2.5-flare`)
3. Result → new **revision** (append-only list per frame); preview
4. **Apply** → `PUT …/{revision_id}/apply` → frame's image updates, `made_from`
   provenance recorded (prompt, mode, style, source-image lineage)
Free plan: 8 one-time tokens total; UI shows balance (doc 02).

### 6.4 Image library (O + S)

Asset browser for frames/storyboards: storyboard images, character/asset references,
library assets (`library_assets` API with sparse fieldsets: `image_url,thumbnail_url,
id,filename,mention_handle,…`). Uploads: type/size validation per §1.1; **Free plan
rate limit** — "You have reached the maximum allowed images uploaded for free users.
Please try again in {timeRange} seconds or upgrade…" (O copy, S logic). `@mention`
handles link library assets into fields (S).

### 6.5 Unsaved-changes guard (S)

"Save changes?" — "Frame {frameNumber} has unsaved changes" [Discard / Cancel / Save]
(guard on navigation).

---

## 7. Sidebar settings (storyboard-scoped)

### 7.1 Tabs & structure (O + S)

`Settings` sidebar tab → sub-tabs: **Storyboard | Activity | Comments | Script Editor**
(each with `tab_title`/`tab_caption`; Activity disabled-copy for legacy boards).

### 7.2 Storyboard tab (O + S, complete option list)

"Storyboard Settings" — "Choose information to track on each frame":
- "Show frame labels while editing" / "Show frame labels in output" (output
  elaboration: "…in places like exported PDFs, Google Slides, and the presentation view")
- "Show icons", "Show frame numbers", "Show word count"
- **Word count source**: Off | a field ("{{fieldLabel}}") | "All fields"
  ("The default word count only uses the '{wordCountSourceFieldLabel}' field…")
- "Show duration" ("Shows the duration of each frame as a text field, and total
  storyboard duration next to the title. You can edit frame duration in the animatic
  view.")
- "Generator view" ("Enables the inline image generator for this storyboard.")
- "Copy settings from…" (pick another storyboard; actions Copy / Hide)
- "Advanced" / "Hide advanced" disclosure

### 7.3 Comments tab (O + S, complete)

- "Enable comments on this storyboard"
- "Hide when editing" / "Hide when presenting" (hide completed)
- "Allow comments on previous versions"
- "Allow comments on the whole storyboard" (+ help: "When off, nobody can start a new
  whole-storyboard comment. Existing ones stay, and replies still work.")
- "Show badges on frames with comments"
- "Notify team members about new comments" (team), "Notify me about new comments"
  (personal; "Comment notifications disabled for {email}"), account-level: "Manage all
  notification settings in your account" / "…enable them in your account settings"
- Save toasts: "Notification preferences saved" / "Sorry, we couldn't save your
  preferences"

### 7.4 Script Editor tab (O + S)

Syncs the frame list to a screenplay-style editor: "Loading frames…", "No frames" →
"In order to use the script editor, create some frames in the window to the left."
"Add new lines with a slash: /" — saves as "Save script"; field filter (All / per-
field "Focus on "{label}"" icon); export "Download script with word count (.docx)";
"Learn about the script editor" lesson.

---

## 8. Animatic player (O + S)

**Purpose** preview frames in sequence. **Entry** "Animatic" tab → client route
`/storyboards/{slug}/player/{frameIndex}` (reload returns to editor — client state).
**Elements** stage (frame image, full-bleed), transport (play/pause, prev/next),
timeline with per-frame segments sized by `duration` (ms; demo = 3500ms), audio track
waveform (waveform accent token `--color-player-waveform-accent`), total duration,
frame counter "Frame N".
**Behavior**
- Audio: **user upload** (WAV/MP3/M4a/Aiff, ≤20MB, ≤13 min — "Audio files must be 13
  minutes or shorter."); server processing (Lambda) "Processing sound file…" with
  Cancel / "Restart processing" / Replace; timeline adopts file length ("Animatic
  duration will be set by the length of the sound file on upload. Current frame
  timings will be stretched to fit the new duration."); length/timing mismatch →
  "Head's up!" modal with "redistribute the frames" (deletes custom timing, even
  distribution)
- Settings (S): show thumbnails in timeline, **ripple edit mode** (duration edits push
  subsequent frames), loop playback ("is_player_looping"), subtitles
  ("is_player_showing_subtitles" + "Subtitle source" = voiceover text), total-duration
  override (locked while an audio file sets it), per-frame duration redistribution
- Guest access: same player at `/s/{slug}/player/{n}` when "Allow animatic playback"
  share toggle is on (§9.3)
- **MP4 export** (paid): panel in Export ▸ Animatic — "Rendering your MP4…" [Cancel
  render]; "Made changes? → Start a new render"; download link appears in-panel; past
  renders show "created {fromNow}". (Render API itself: open gap, doc 10)

---

## 9. Sharing

### 9.1 Share modal (O — fully captured)

**Entry** header "Share storyboard" button. `modals.share_storyboard` +
`shareable`/`user_permission` i18n. **Tabs** **Team access | Review link**.

### 9.2 Review link tab (O, complete)

- Public URL `https://app.boords.com/s/{short_slug}/frame` with copy input + open
  button
- "Add reviewer emails" (comma list → `share_recipients` writes)
- **Permissions** (5): Allow comments · Hide completed · Allow storyboard-wide
  comments · Allow comments on old versions · Show version number
- **Appearance** (10): Show as grid · Allow animatic playback · dark mode · image
  borders · frame numbers · label text · icons · frame status · storyboard status ·
  Word count
- **Require passphrase** — locked on Free ("Solo" badge); server:
  `storyboard_password.json` + `verify.json` endpoints
- "Set storyboard sharing defaults" — paid; toasts "Sharing defaults saved/reset"
- Upgrade CTA footer

### 9.3 Guest experience (O — captured unauthenticated)

- `/s/{slug}` grid, `/s/{slug}/frame/{n}` frame view, `/s/{slug}/player/{n}` animatic
- Page title: "{name} (frame {n}) (Frame Editor) · Boords"; "Made with Boords" badge
- Frame content + **comments visible to guests** (client/producer threads, "2
  COMMENTS"); "no account needed" copy
- Bootstrap: `GET /s/{slug}.json` sanitized payload (doc 05; sample in `evidence/`) +
  comments/coverpage/audio/owner-features fetches (doc 03)
- Cloudflare managed challenge blocks non-browser clients (O: curl 403); real Chrome
  passes silently
- Password-protected boards: passphrase entry before content (S endpoints + flag
  `password_protected`)

---

## 10. Settings (account/team level) — walked live 2026-12-09

### 10.0 Account menu (avatar button, S + O)

Top: user email + PlanTag (click → billing). Context block: onboarding-call flyover
(eligible teams) or Free-plan lesson card (unwatched lessons, `PlanSlug==="v2026_free"`).
Items: **Home** (`/`) · **Settings** (`/settings/account/profile`) · **Manage team**
(`/settings/team/manage` or `/settings/team/{adminTeamId}/manage`) · Free plan:
**Plans & pricing** (opens `inlinePricing` flyover) / paid: **Billing & invoices**
(`/billing`) · **Connections** (`/settings/team/connections` — rendered only when
`BoordsConfig.McpVisible`) · help block (`dIe`: Help docs / Video tutorials /
Community / Partner program) · **Dev Plan Editor** (dev builds) · **Log out**
(`/logout`). Mobile variant: same menu under a 36px banner (`IIe`); trialing plans get
an [Upgrade] button in that banner.

### 10.1 Settings hub (all pages walked, O)

Shell: "Back to app" + two nav groups:
- **{TEAM NAME}**: Users · Settings · Statuses · Sharing · Domain · Usage ·
  **API & Webhooks** · Connections
- **ACCOUNT**: Email & Profile · Billing · Security · Notifications · Other Teams

**Users** (`/settings/team/manage`) — "ACTIVE TEAM MEMBERS (1) • SEATS USED (1/5)";
"Invite via link" (shared invite link, §10.3) + **user-type dropdown ("Full access")**
+ [Invite]; member rows (avatar, name, email, role "Owner"). Invite wire:
`POST /settings/team/{teamId}/invite.json {emails, role, projects_with_access}`.
Form validations (i18n): "No valid email addresses found", "Please select a project to
invite these users to", "Please select a user type for these users"; buttons [Continue
/ Skip] or [Send invitations → "Sending…"]. Join: `/teams/join?token={invite_token}`
→ `pre_signup_invitation` flyover.

**Statuses** (`/settings/team/statuses`) — five built-in **categories** (bundle
`Qoe`, O on board): `draft` "Draft" ("Not ready for anyone yet"; legacy "No
status"/"None") · `in_progress` "In progress" ("Being worked on") · `review_needed`
"In review" ("Waiting for feedback"; legacy "Review Needed") · `changes_required`
"Changes requested" ("Feedback to act on") · `approved` "Approved" ("Signed off").
Limits: **name max 40 chars, max 10 custom statuses per category**; endpoint
`GET /api/dashboard/team/{id}/statuses` (`{statuses, can_manage, settings_url}`);
`FB="__edit_statuses__"` edit affordance.

**Sharing** (`/settings/team/sharing`) — team-level storyboard sharing defaults
(paid feature `sharing_defaults`; "Sharing defaults saved/reset" toasts).

**Domain** (`/settings/team/domain`) — branded subdomain `{name}.boords.com` (paid
`subdomain`; `admin_domain`; `POST /api/subdomain/{team_id}` + `/verify`).

**Usage** (`/settings/team/usage`) — "Plan usage — Free plan — Compare plans";
**"Plan limits"** meters (O): "Team members — 5 included on this plan — **1 of 5** —
Manage team" · "Active storyboards — 5 included on this plan — **1 of 5**".

**API & Webhooks** (`/settings/team/api`) — public `bap_…` keys (Owner/Admin; shown
once; optional expiry; actions attributed to the creator) + webhook targets.

**Connections** (`/settings/team/connections`) — **Slack** (per-team; O: "Slack
isn't set up for this team" + [Install]; `GET /api/notifications/slack_connection`) +
MCP (AI-agent integration; gated by `BoordsConfig.McpVisible`).

**Email & Profile** (`/settings/account/profile`) — "Name & Tax Information" (Name,
**Country of Residence** — Stripe tax); "Email Address" (per-sign-in-method display,
e.g. "Signs in with {google-email}"); **Profile Image** ("JPG or PNG, less than
1MB"); **AI Settings**: "Enable AI tools (Required for Script Import and Boords
Agent)" + "Enable AI image generator" (per-user toggles); **Delete account**
("Deleting your account is permanent. It removes your Boords account and all of its
data, and there is no way to undo it." — re-auth per auth method: password /
password+2FA / Google email-link "…works for one hour").

**Billing** (`/billing`) — plan cards + checkout (doc 02 pricing table; "Get {Plan}"
→ `/checkout/v2026_{plan}/{monthly|yearly}` → Stripe payment link).

**Security** (`/settings/account/twofactor/new`) — 2FA setup; on Free: "Upgrade
Required — Get Two-Factor Authentication — Upgrade to **Team** to get an additional
layer of security for you and your team." (Team-plan gate; the feature-matrix name is
`twofactor`/`studio`).

**Notifications** (`/settings/account/notification`) — **Email notifications**:
"New comments on storyboards and scripts" · "@mentions and replies to your comments";
**Inbox notifications**: "You always see mentions, replies, and status changes on
your comments. To get every comment on a storyboard, script, or project, **follow it
from its bell**." + "Auto-follow new storyboards I add" · "Auto-follow new scripts I
add" (**follow/watch model** — also `project_notification_preference{watch_in_app,
email_for_comments}` in the projects API); **Slack DM notifications**: "Get Slack DMs
for inbox notifications: mentions, replies, comment status changes, and comments on
storyboards and scripts you follow."

**Other Teams** — team switcher management.

### 10.2 Appearance (S + O)

Theme picker: **Light | System | Dark** (dark is the live default in the demo — O,
`dark` class on body; tokens in doc 12).

---

## 11. Exports (see doc 08 for protocol)

- **Dropdown** (O): 220px multi-panel drawer, 8 targets, 3 groups — PDF (Free),
  Slides (PPTX paid / Images Free), Animatic (MP4 paid), Images / After Effects /
  Premiere-Resolve / Script / Google Sheets (paid `bulk_export`)
- **PDF modal** (O, end-to-end): Front cover | Content | Back cover tabs; Appearance
  (layout "Three up", aspect, image size %, background color, text color, font);
  FRAMES / FOOTER / LANGUAGE sections; cover = "Use PDF cover builder" (theme colors +
  footer text) | "Use custom front cover" (upload bespoke PDF; "Processing upload… /
  Cancel this upload") | "No front cover"; "Remove watermarks" (paid); generation is
  **client-side** (~10s, zero network) → "PDF Ready" / "5 pages" → download
  "{DocName}_{vN}.pdf"; troubleshoot: "PDF Looking Strange?" + training-video tip;
  Free output carries the tiled "Boords.com • Free Version" cover watermark (C in
  `evidence/` PDF)
- **Slides modal** (O): PowerPoint tab locked on Free ("Upgrade for PowerPoint");
  Images tab = one PNG per slide, client-side ZIP ("Adding frame {done} of {total}" →
  "Packing your ZIP file")
- **Job panels** (S, full client logic): progress "Starting…" → "Adding frame {n} of
  {total}" (bar 9→95%) → "Preparing your ZIP file" → "Your ZIP file is ready";
  [Cancel]; auto-email fallback "It downloads as soon as it's ready, or we can email
  the link to {email} instead. The link works for 24 hours." (fires on pagehide via
  keepalive, or after 600s); duplicate-label warning; "Use 'Label' as filename"

---

## 12. Notifications, toasts & modals catalog

- **Notification bell** — `user_notification` activity feed (status_change payloads,
  comment events); toasts on local events ("Settings updated", "Link copied to
  clipboard", "Frame … has been saved!", project events §3)
- **Modal catalog** (S, `modals.*` — 160 strings): delete_comment · new_project ·
  new_storyboard · archive · move_storyboard · share_storyboard · user_permission ·
  limitReached · share · frame_limit · paymentPaused · freeLockout · pastDueLockout ·
  paymentLockout · sunsetLockout · expiredTrialLockout
- **Confirmation style** — destructive actions always name the object ("Frame {n} has
  unsaved changes", "This cannot be undone") and pair the confirm button with a
  neutral Cancel; account deletion requires password/2FA/email-link re-auth

---

## 13. Coverage matrix (state 2026-12-09)

| Surface | Read/interacted | Live-captured requests | Static-complete | Notes |
|---|---|---|---|---|
| Login | O | O | S | Google exchange not captured |
| Signup/onboarding | — | — | S | full copy; not run (needs new account) |
| Dashboard (new IA) | O | O | S | Home/Assets/Activity/Team/Archive, Grid/Board/List, ⌘K, lessons |
| Board canvas/frames (new UI) | O | O | S | Quick Generate, Shot/Cast chips, Edit/Review, Storyboard/Shot list |
| Frame editor | O | O | S | full toolbar/shortcuts |
| AI generator | O (1 live gen) | O | S | **option lists CLOSED** (doc 07: providers/styles/modes/qualities); Quick Generate panel UI not re-opened |
| Image library / Assets | O | O | S | folders (Props/Locations/Characters/Unfiled), Playground |
| Animatic | O | O | S | MP4 render API open |
| Export PDF/Slides | O (PDF executed) | O | S | |
| Job panels (Images/AE/PR) | — | — | S | paid; not executed |
| Share modal | O | O | S | team-access tab API open |
| Guest review | O (incognito) | O | S | |
| Settings (all 13 hub pages) | **O** | **O** | S | walked 2026-12-09; invite wire S |
| Billing/checkout | **O** | **O** | S | pricing table + Stripe payment-link flow |
| Admin panel | O | O | — | `/admin` → 404 (documented) |
| Script editor | O | O | S | |
| Templates (7, full specs) | **O** | **O** | S | Team-plan-gated (not "Studio") |
| Activity/Archive/People views | **O** | **O** | S | |
| Lessons/Help | O (pills + panel) | — | S | |
