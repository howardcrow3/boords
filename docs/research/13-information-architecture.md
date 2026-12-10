# 13 — Information architecture

The object model, identity system, route tree, and navigation model, as a spec for
layout and URLs. Sources: live captures (O), public bundle route table + i18n (S),
API payloads (C).

## 1. Object hierarchy

```
Team (1127811, slug 7QFYdn7)
├── Members (user 1128868…; roles: admin / member / …; per-user
│   authentication_token, Rebound email settings, notification prefs, theme)
├── Invitations (email + user_type + optional project scope; token-based join links)
├── Subdomain (admin_domain, paid)
├── Templates (7 on demo — full specs O 2026-12-09; **Team-plan-gated**):
│   Animation (16x9, 5 fields, 12 frames) · Commercial (16x9, 5, 12) ·
│   Short Film (16x9, 4, 24) · Social Portrait (4:5, 5, 8) · Social Reels (9:16, 5, 6)
│   · Social Square (1x1, 5, 8) · Training Video (16x9, 5, 18)
│   + "New Template" (name → create); `GET /api/dashboard/templates/{team_hashid}`
├── Characters (cast: Sarah/Alex/Sam/Leo on demo; per-character LoRAs for AI
│   consistency; "Use in Shot" flow; asset-library "Characters" folder)
├── API keys (X-API-KEY)
├── Team logos / branding
└── Projects (1356243, slug e5xxwk-demo-project)
    ├── owner: { type: "team", id, name, user_id, role }
    ├── share_enabled (project-level public share; /p/{slug} route)
    ├── project order (draggable; persisted)
    └── Storyboards (2531774, slug oom8p1-alder-left-on-the-worktop-demo,
        short_slug oom8p1, permaslug oom8p1)
        ├── frame_fields[] (id, label, icon, isEnabled) → denormalized columns
        │   (reference, voiceover, direction, note_N) + field_data
        ├── Frames (32287583…)
        │   ├── image (peacock CDN: large_image_url, thumbnail_image_url)
        │   ├── layers (draw/text/shape; flattening lossy)
        │   ├── duration (ms; animatic)
        │   ├── status (per-frame)
        │   ├── voiceover / reference / direction / field_data
        │   ├── group_id
        │   └── Revisions (append-only; 3160565…; AI: gc:{uuid} request_id,
        │       provider openai, resolved_model gpt-image-2.5-flare, made_from
        │       provenance, generator_preferences + seed)
        ├── Comments (per-frame + storyboard-wide; client/producer;
        │   guest-readable when enabled)
        ├── Versions (version_number, version_count, newest_version,
        │   versions[]; per-version comment retention is a share toggle)
        ├── Activity (user_notification feed; status_change payloads)
        ├── Audio (single track: audio.json, Lambda-processed; ≤20MB/13min)
        ├── Cover page (coverpages/{id}.json: cover + endslate theme/upload)
        ├── Sharing (public_url /s/{short_slug}, permissions ×5, appearance ×10,
        │   share_recipients, password_protected, defaults)
        ├── MP4 renders (paid; "created {fromNow}" history)
        └── scripts? (scripts are siblings — see below)
    └── Scripts (3990) — screenplay documents with their own comments, share
        (/sc/{share_slug}), password endpoints, and script→frame sync
        (script editor tab)
```

Side entities: **Library assets** (per-storyboard/team images; mention_handle),
**Library mentions** (`@handle`), **AI tokens** (team quota, `GET /api/tokens/{team_id}`),
**Notifications** (user_notification + event + event_status), **Feature matrix**
(`GET /api/features/{user_id}` — 31 features, doc 02), **Peacock** (image CDN,
`peacock.boords.com` — `?keep=true&crossorigin` / `?crossorigin20=true` params).

## 2. Identity system (dual-key, stable)

| Key | Example | Used in |
|---|---|---|
| Numeric id | `2531774` | API paths, realtime channels, coverpage/audio JSON routes |
| Short hashid | `oom8p1` | public URLs (`/s/{short_slug}`), internal board URLs (`/storyboards/{short_slug}-…`), download job API |
| Full slug | `oom8p1-alder-left-on-the-worktop-demo` | board URL (short_slug + "-" + slugified name) |
| permaslug | `oom8p1` | stable public identity across renames (guest re-fetch key) |
| share_slug | `sc/…`, `b/…` | script/board public short links |
| hashid (id) | storyboard `hashid` field | some API paths (`/templates/{hashid}`) |
| gc: request id | `gc:{uuid}` | AI generation jobs |

URLs use slugs (human-stable); APIs mix numeric ids and hashids per endpoint; realtime
channels key off numeric ids (doc 06).

## 3. Route tree (complete as known)

### App (auth required) — walked 2026-12-09
```
/                          dashboard home (Home view)
/library/{teamHashid}      Asset Library (Assets) [+ /playground — needs ai_image_generator_enabled]
/activity/{teamHashid}     team activity feed (30-day window default)
/people/{teamHashid}       team members (Team)
/archive/{teamHashid}      archived items
/templates                 SPA-internal view (server 404 on hard nav; pushState+popstate)
/characters                SPA-internal view (server 404; character pipeline — "Use in Shot")
/projects…                 (project views)
/teams/join?token=…        invite join
/storyboards/{slug}/       board (Edit | Review modes; Storyboard | Shot list views)
/storyboards/{slug}/player/{n}   animatic player (client state)
/storyboards/{slug}/export-pdf   PDF export modal (also Cmd+S/P, #export hash)
(frame editor = pure client state; /frame/{n} is a server 404)

Settings hub (all 200):
/settings/team/manage      Users (members + invite)
/settings/team/general     Settings (team general)
/settings/team/statuses    Statuses
/settings/team/sharing     Sharing defaults (paid)
/settings/team/domain      Domain (paid subdomain)
/settings/team/usage       Usage (plan-limit meters)
/settings/team/api         API & Webhooks
/settings/team/connections Connections (Slack + MCP; McpVisible-gated)
/settings/account/profile  Email & Profile (tax info, avatar, AI toggles, delete)
/settings/account/password  password change
/settings/account/twofactor/new  Security (2FA; Team-plan-gated)
/settings/account/notification  Notifications (email/inbox/slack, follow prefs)
/settings/account/membership    Other Teams

Billing:
/billing                   in-app plan page (4 plan cards)
/billing/stripe            Stripe-hosted customer portal
/checkout/v2026_{plan}/{monthly|yearly}   → redirects to Stripe payment link (freq REQUIRED)
/checkout/credits          AI-token top-up
/checkout/hosted           hosted checkout
/confirm/:plan/:frequency  checkout confirm
/admin                     → 404 (probed 2026-12-09; title empty)
```

### Public (no auth)
```
/s/{short_slug}            review grid
/s/{short_slug}/frame/{n}  review frame view
/s/{short_slug}/player/{n} review animatic
/s/{short_slug}.json       public bootstrap payload (doc 05)
/storyboards/{short_slug}/comments.json   public comments
/coverpages/{id}.json, /storyboards/{id}/audio.json, /api/features/{user_id}
/p/{project_slug}          project share (→ /login when share_enabled=false, O)
/sc/{share_slug}, /b/{share_slug}   script/board short links
/login, /signup, /resend_confirmation
/openapi/latest.json       public API spec (evidence/)
```

### Non-app
```
boords.com/learn, boords.com/docs   help/tutorials (external)
fonts.boords.com/blackbird/         webfonts
vite-assets.boords.com/vite/assets/ 38 JS/CSS chunks
peacock.boords.com                  image CDN (Peacock = AI-image wrapper, doc 02)
```

## 4. Navigation model

- **App shell (2026-12)**: left icon rail (team switcher, Home/Assets/Activity/Team/
  Archive, help, "What's new?") + top banner `3em` (`--layout--banner--height`) with
  breadcrumb, notifications bell, user menu; ⌘K workspace search
- **Dashboard**: projects panel (left; draggable reorder; Select/Sort/Filter) ↔ item
  table (Grid | Board | List views; last-active sort; comment counts; status pills)
- **Board (2026-12)**: header (breadcrumb; title + version + status menu + duration;
  options, bell, people, Export, **Edit | Review** modes) + toolbar
  (**Storyboard | Shot list**, zoom slider, frame tools) + frame grid (image, Refine +
  revision stepper + lock, label, field stack with Shot/Cast chips, Quick Generate bar)
  + right sidebar `420px` (Settings | Comments | Activity tabs, "Open sidebar")
- **Sidebar settings** → 4 sub-tabs: Storyboard, Activity, Comments, Script Editor
- **Follow model**: storyboards/scripts/projects followable "from their bell" → inbox
  notifications; per-project `project_notification_preference{watch_in_app,
  email_for_comments}`; auto-follow prefs for new items (account notifications)
- **Modals** for: new storyboard/project, move, archive, share, exports (PDF/Slides),
  lessons, lockouts
- **Guest shell**: same board layout, no left nav, "Made with" badge, limited
  interactions (comment if allowed)

## 5. Status & version vocabulary (updated 2026-12-09)

- **Status categories** (bundle `Qoe`; team-customizable within limits): `draft`
  "Draft" ("Not ready for anyone yet") · `in_progress` "In progress" · `review_needed`
  "In review" ("Waiting for feedback") · `changes_required` "Changes requested" ·
  `approved` "Approved" ("Signed off"); each category carries legacy label aliases
  (e.g. review_needed ← "Review Needed"); **limits: name ≤ 40 chars, ≤ 10 custom
  statuses per category**
- **Storyboard status** (O): `review_needed` (display "In review") on the demo
- **Frame status**: per-frame, same vocabulary, colored pills
- **Versions**: append (`version_count` increments), `version_number`,
  `newest_version`, `versions[]`; share toggle "Show version number"; comments on old
  versions toggle
- **Generation states** (AI): pending → `gc:{uuid}` → resolved → revision created →
  applied/superseded (append-only; applied revision is the frame image); per-frame
  `generator_processing` / `generator_error` / sidekiq worker id; image **lock**
  prevents overwrite
- **Audio states**: none → uploading → "Processing sound file…" (Lambda) → ready /
  failed ("Restart processing")
- **Export job states**: (direct) starting → adding frames → preparing → completed
  (url) | failed (→ email) | canceled; (email) link expires in 24h
- **Subscription states**: active / past_due / unpaid / trialing / canceled (+
  paused/incomplete; `freeloader`, `isProfessionalFree`, `is_expired_trial`)

## 6. Realtime topology (doc 06, 8 channel families)

Keyed per-numeric-id: storyboard content/frames, comments, script (Yjs WS relay),
activity, tokens/balance, versions, notifications, presence. Pusher auth via
`POST /pusher`. Guest pages subscribe read-only (observed invalidation re-fetch of
`/s/{permaslug}.json`).

## 7. Naming & display conventions

- Document titles: `{Name}` + optional `({versionName})`; guest page:
  `{name} (frame {n}) (Frame Editor) · Boords`
- Export file names: `{DocName}_{vN}.pdf` (O), `{DocName}` for other formats; optional
  "Use 'Label' as filename"
- Plan names: v2026 slugs in code (`v2026_free|solo|pro|team|agency`); UI says
  "Professional" (MP4 copy), "studio" (recommended_plan), "Solo"/"Pro" badges; trial
  state `trialing`; legacy "Professional Trial" / "Workflow" plan tags
- Watermarks: Free exports "Boords.com • Free Version" (tiled, cover page, O/C); guest
  page "Made with Boords"
- Aspect ratios (canonical 7): Portrait 9:16, Landscape 16:9, Square 1:1, Social 4:5,
  TV 4:3, Widescreen 1.85:1, Anamorphic 2.40:1
