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
├── Templates (7 on demo: Commercial 16:9, Social Reels 9:16, Social Square 1:1,
│   Social Portrait 4:5, Animation 16:9, …; ids + field sets; Studio-gated)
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

### App (auth required)
```
/                          dashboard ("Project Dashboard")
/projects…                 (project views)
/templates/{hashid}        template views (Studio-gated)
/teams/join?token=…        invite join
/storyboards/{slug}/       board
/storyboards/{slug}/frame/{n}    frame editor (client state)
/storyboards/{slug}/player/{n}   animatic player (client state)
/storyboards/{slug}/export-pdf   PDF export modal (also Cmd+S/P, #export hash)
/settings/team/{id}/…      team settings pages (statuses, members, keys,
                           notifications, domain, usage, connections)
/account…                  account settings (profile, email, password, 2FA,
                           notifications, appearance)
/billing                   billing (→ Stripe)
/billing/stripe            Stripe-hosted billing page
/checkout/{plan}[/{monthly|yearly}]   checkout (plan = v2026_* slugs)
/checkout/credits          AI-token credit purchase
/confirm/:plan/:frequency  checkout confirm
/admin/*                   internal panel (not probed; expect permission-gated)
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

- **App shell**: top banner `3em` (`--layout--banner--height`) with team switcher,
  search, notifications bell, user menu; full-height app below
- **Dashboard**: project list (left) ↔ content (right); Personal/Team project tabs
- **Board**: header toolbar (back, title+version+status, view tabs Editor|Animatic,
  comments, Export, Share, settings, logo toggle) + canvas + right sidebar `420px`
  (Settings | Comments | Activity tabs)
- **Sidebar settings** → 4 sub-tabs: Storyboard, Activity, Comments, Script Editor
- **Modals** for: new storyboard/project, move, archive, share, exports (PDF/Slides),
  lessons, lockouts
- **Guest shell**: same board layout, no left nav, "Made with" badge, limited
  interactions (comment if allowed)

## 5. Status & version vocabulary

- **Storyboard status** (O): `review_needed` (display "Review needed") — category
  string; team-configurable statuses (settings page) with colors from the
  field-option/semantic scales
- **Frame status**: per-frame, same vocabulary, colored pills
- **Versions**: append (`version_count` increments), `version_number`,
  `newest_version`, `versions[]`; share toggle "Show version number"; comments on old
  versions toggle
- **Generation states** (AI): pending → `gc:{uuid}` → resolved → revision created →
  applied/superseded (append-only; applied revision is the frame image)
- **Audio states**: none → uploading → "Processing sound file…" (Lambda) → ready /
  failed ("Restart processing")
- **Export job states**: (direct) starting → adding frames → preparing → completed
  (url) | failed (→ email) | canceled; (email) link expires in 24h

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
