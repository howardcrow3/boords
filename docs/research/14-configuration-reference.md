# 14 — Configuration reference

Every configuration surface in Boords, with the complete option list and where each
value lives (payload field / API / localStorage). This is the "settings catalog" a
reproduction must implement. Sources: O observed, S static (i18n + code), C captured
payload.

## 1. Appearance

| Setting | Options | Scope / where stored |
|---|---|---|
| Theme | Light / **System** / Dark (dark observed as live default) | per-user (account → Appearance); applies `theme-light`/`dark` classes; tokens doc 12 |
| Team logo on board | toggle "Show Team logo on storyboard edit view" | per-user pref; toast "Changes saved" / "Error saving preferences" |

## 2. Storyboard settings (right sidebar → Settings → Storyboard)

"Choose information to track on each frame" — payload fields on the storyboard (C in
guest + internal payloads where noted):

| Setting | Option | Payload field |
|---|---|---|
| Show frame labels (editing) | on/off | `include_label_text_in_edit_view` |
| Show frame labels (output) | on/off | `include_label_text_in_output` (guest-visible, C) |
| Show icons | on/off | (guest: `include_icons_in_pdf`-family flags) |
| Show frame numbers | on/off | `include_frame_number_in_pdf` (C) |
| Show word count | on/off + source: **Off** \| **a field** \| **All fields** | `share_with_word_count`-family + word-count source field |
| Show duration | on/off ("…total storyboard duration next to the title…") | `preferences.show_storyboard_duration: true` (C) |
| Generator view | on/off ("Enables the inline image generator") | `has_premium_features`-adjacent / `generator_view` flag |
| Frame border | on/off | `has_frame_border` (C) |
| **Frame fields** | list of {id, label, icon, isEnabled}; add/rename/enable/disable; default set: Label, Voiceover (mic), Action, Notes | `frame_fields` (C: real array in guest payload; double-JSON in internal payloads) → denormalized frame columns |
| Copy settings from… | pick another storyboard → Copy | cross-board settings clone |
| Advanced | disclosure (extra options) | — |

## 3. Comments settings (sidebar → Settings → Comments)

| Setting | Default (demo) |
|---|---|
| Enable comments on this storyboard | on (`has_comments_enabled: true`, C) |
| Hide completed — when editing / when presenting | off |
| Allow comments on previous versions | off |
| Allow comments on the whole storyboard | on (else "Existing ones stay, and replies still work") |
| Show badges on frames with comments | on |
| Notify team members about new comments | on |
| Notify me (personal) about new comments | on (per-user override; "Comment notifications disabled for {email}") |
| Account-level default | account → Notifications ("Manage all notification settings in your account") |

## 4. Sharing (Share modal)

| Group | Setting | Gating |
|---|---|---|
| Link | public URL `/s/{short_slug}` (auto) | |
| Link | reviewer emails (share_recipients) | |
| Permissions | Allow comments | |
| | Hide completed | |
| | Allow storyboard-wide comments | |
| | Allow comments on old versions | |
| | Show version number | |
| Appearance | Show as grid · Allow animatic playback · dark mode · image borders (`has_frame_border`) · frame numbers · label text (`include_label_text_in_output`) · icons · frame status · storyboard status (`status` guest-visible) · Word count | |
| Security | Require passphrase (`password_protected`; verify endpoint) | paid (Solo badge) |
| Defaults | "Set storyboard sharing defaults" | paid |
| Project share | `share_enabled` on project → `/p/{project_slug}` | demo: off (O) |

## 5. Export configuration

### 5.1 PDF (per-storyboard, persisted)

| Group | Setting | Options |
|---|---|---|
| Front cover | type | "Use PDF cover builder" / "Use custom front cover" (upload PDF) / "No front cover" |
| Front cover | theme | logo (team), background color, foreground color (cover model: `theme:{logo_url, logo_is_processing, background_color, foreground_color}`) |
| Front cover | footer text | `document_secondary_info` |
| Content | layout | "Three up" (frames per page), aspect (Widescreen…), **Image size %** |
| Content | colors | background color, text color |
| Content | font | font picker (matter family) |
| Content | FRAMES / FOOTER / LANGUAGE | sections in modal |
| Back cover | type | builder / custom / none (endslate model) |
| Watermark | Remove watermarks | paid (`hide_watermarks`) |

Stored via `PUT /coverpages/{storyboard_id}.json` (cover + endslate objects) +
`pdf_cover.json` / `pdf_footer_logo.json` (+ version/restore endpoints for the footer
logo).

### 5.2 Slides

Same Appearance/FRAMES/FOOTER/LANGUAGE set; format = PowerPoint (paid) | Images
(Free, one PNG/slide); "Editable text and images" (PPTX).

### 5.3 Download jobs (Images / AE / Premiere-Resolve)

| Setting | Behavior |
|---|---|
| Use 'Label' as filename | on/off (`storyboard.use_frame_labels_as_filenames`) |
| Delivery | direct (auto-download) vs email (24h link) |
| project param | `after_effects` \| `premiere_resolve` \| (absent = images) |

### 5.4 Script / XLSX

Script: PDF / Word (.docx with word count) / Markdown / Plain text. XLSX: include frame
images on/off, include comments on/off.

### 5.5 Animatic

| Setting | Constraint |
|---|---|
| Audio file | WAV/MP3/M4a/Aiff, ≤20MB, ≤13min; replaces track; drives timeline length |
| Subtitles | on/off + "Subtitle source" (voiceover text) |
| Loop playback | on/off (`is_player_looping`, C) |
| Ripple edit mode | on/off |
| Show thumbnails in timeline | on/off |
| Total duration override | locked while audio file sets duration |
| Per-frame durations | ms; editable in animatic; "redistribute the frames" on mismatch |
| MP4 export | paid; render queue with cancel/re-render |

## 6. Frame-level settings (per frame, not global)

Field values (denormalized columns), status (from team status list), duration (ms),
camera-movement overlay (zoom in/out, tilt up/down, pan left/right — one per frame,
removable), background image + fill, layers (draw/text/shape), group_id.

## 7. Team settings (walked 2026-12-09)

| Surface | Settings |
|---|---|
| Users (`/settings/team/manage`) | roles ("Owner", "Full access" user type…), invite (emails + user type + optional project scope; `POST …/invite.json {emails, role, projects_with_access}`), **shared invite link** ("Invite via link" — public join), seat meter ("SEATS USED (1/5)"), removal |
| Statuses (`/settings/team/statuses`) | 5 built-in categories (draft / in_progress / review_needed / changes_required / approved, each with description + legacy aliases) + **≤10 custom per category, name ≤ 40 chars**; `GET /api/dashboard/team/{id}/statuses` |
| Sharing (`/settings/team/sharing`) | team-level storyboard sharing defaults (paid `sharing_defaults`) |
| API & Webhooks (`/settings/team/api`) | public `bap_…` keys (Owner/Admin, shown once, optional expiry) + webhook targets |
| Connections (`/settings/team/connections`) | **Slack** (per-team install; DM notifications), **MCP** (AI-agent; `BoordsConfig.McpVisible`) |
| Domain (`/settings/team/domain`) | branded subdomain `{name}.boords.com` (paid `subdomain`; `admin_domain`; verify flow) |
| Usage (`/settings/team/usage`) | plan-limit meters (members, active storyboards) + "Compare plans" |
| Templates | 7 team templates (aspect/fields/frames specs — doc 13) — **Team-plan-gated** |
| Branding | team logo (used on covers, editor toggle) |
| AI tokens | balance display (8 on Free); credit purchase (`/checkout/credits`) |

## 8. Account settings (walked 2026-12-09)

| Surface | Settings |
|---|---|
| Email & profile | **Name & Tax Information** (name, **Country of Residence** — Stripe tax), email display per sign-in method, profile image (JPG/PNG < 1MB), **AI Settings: "Enable AI tools (Required for Script Import and Boords Agent)" + "Enable AI image generator"** (per-user), account deletion (password / password+2FA / Google email-link re-auth; "…works for one hour") |
| Security (2FA) | TOTP setup at `/settings/account/twofactor/new` — **Team-plan-gated** on Free ("Upgrade to Team…") |
| Notifications | **Email**: new comments on storyboards & scripts; @mentions & replies. **Inbox**: follow-based (follow storyboards/scripts/projects "from their bell"; auto-follow new storyboards/scripts I add). **Slack DMs** (per team; mentions/replies/status changes/comments on followed items) |
| Appearance | theme: Light / System / Dark (doc 12) |
| Billing | in-app plan page (`/billing`) + Stripe customer portal (`/billing/stripe`); plan, frequency (monthly/yearly — yearly "Save 33%"), invoices; billing-alert banner "[ACTION NEEDED]…" on past-due |
| Other Teams | team membership management |

## 9. App-level constants (BoordsConfig, C in shell)

| Constant | Demo value | Meaning |
|---|---|---|
| `mediaLambdaAudioEnabled` | true | voiceover/animatic audio processed by AWS Lambda |
| `AiCouponId` | "aicredits" | promo code for AI credits |
| `FirstMonthCouponId` | (set) | first-month discount coupon |
| `Sale` | (flag) | sale mode |
| `signups` | 5014 | signup funnel id |
| plan slugs | `v2026_free/solo/pro/team/agency` | 2026 lineup (doc 02) |
| `newCustomerOffer` | (flag) | new-customer pricing offer |
| `McpVisible` | (flag) | shows the Connections (MCP) settings item in the account menu |

## 10. Client-local state (localStorage, S)

`selectedTeamId` (team switcher), `media-chrome-pref-muted` / `-subtitles-lang` /
`-volume` (player prefs), `lastSeenSurveyDate` (survey cadence),
`wizard_sidebar_opened` (onboarding wizard), `fslightbox-types`, `debug`, `test`.

## 11. Free-plan limit catalog (what limits exist on Free)

**Observed on the Usage page (2026-12-09):**
- **Team members**: 5 included (1 of 5 used on demo)
- **Active storyboards**: 5 included (1 of 5 used on demo)

**From code/captures:**
- **AI image tokens**: 8 one-time (team)
- **AI provider**: only GPT Image 2.5 Flare (`available_on_free_plan: true`); Sunburst
  and quality > auto are paid
- **Image uploads**: rate-limited ("maximum allowed images uploaded for free users…
  try again in {timeRange} seconds")
- **Boards/frames**: `frame_limit` / `limitReached` modals (free-plan limits apply
  unless `isProfessionalFree`/`freeloader` states)
- **Watermarks** on exports + guest page
- **Gated features** (31-feature matrix, doc 02): e.g. `bulk_export`, `mp4`,
  `hide_watermarks`, `subdomain`, templates (Team), 2FA (Team), passphrase, sharing
  defaults, PowerPoint slides, MP4, past-due/timing gates
