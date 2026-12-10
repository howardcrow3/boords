# 03 — Internal web-app API

The app's own API on `app.boords.com` — distinct from the public `/v1` API (doc 04).
All first-party responses are Rails; most JSON. Legend: **O** = observed live, **S** = found
statically in the bundles. Paths with `{id}` use numeric ids unless noted (public share routes
use slugs/hashids).

## Dashboard

| Method & path | Notes |
|---|---|
| `GET /api/dashboard/projects` **O** | `{data:{attributes:{team, projects[], memberships[], recent_team_ids[]}}}` — projects include `share_slug, share_enabled, share_with_password, share_password (redacted), share_expires_at, parent_id (nesting), template_id, project_notification_preference{watch_in_app, email_for_comments}` |
| `GET /api/dashboard/projects/{id}/item_order` **S** | reorder projects |
| `GET /api/dashboard/team/{id}` **O** | team object (plan, admin, `max_users:5`, `scripts_enabled`, `is_shared_invite_token_enabled`, `shared_invite_token (redacted)`) |
| `GET /api/dashboard/team/{id}/home/summary` **O** | `{counts:{all, storyboard, script}, projects[]}` |
| `GET /api/dashboard/team/{id}/home/items?type=all&sort=updated_at&order=desc&limit=48` **O** | `{items[], next_cursor}` — items denormalize storyboard/script (slug, `short_slug`, `denormalized_frames`, `comment_count`, `last_comment_created_at`, `cover_image`, `frame_thumbnails[]`, status) |
| `GET /api/dashboard/team/{id}/permissions` **O** | see doc 02 |
| `GET /api/dashboard/team/{id}/statuses` **O** | `{statuses[5], can_manage, settings_url}` |
| `GET /api/dashboard/team/{id}/library_assets`, `…/library_asset_folders` **S** | |
| `GET /api/dashboard/storyboards/{id}/breadcrumb` **O** | `{data:{attributes:{project_hierarchy:{id,name,slug,parent}, team_name, team_id}}}` |
| `GET /api/dashboard/templates/{team_hashid}` **O** | team templates (7 on demo; specs in doc 13/11) |
| `GET /api/dashboard/archive/{team_id}` **O** | archived items (`/archive/{teamHashid}` page) |
| `GET /api/dashboard/team/{hashid}` **O** | team by **hashid** variant (library/manage pages) |
| `GET /api/teams/{team_id}/events?from={ISO}&to={ISO}` **O** | **team activity feed** (`/activity/{teamHashid}` auto-loads a 30-day window: `?from={now-30d}&to={now}`) |
| `GET /api/dashboard/projects/{id}` **O** | single project |
| `GET /api/dashboard/projects/{id}/scripts` **O** | project's scripts |
| `GET /avatar/{user_id}/user` **O** | user avatar |
| `GET /api/notifications/unread_count` **O** | bell badge (fetched on every page load) |
| `GET /api/notifications/slack_connection?team_id={id}` **O** | Slack integration state (notifications page: "Slack isn't set up for this team" + Install) |
| `GET /account/me.json` **O** | account: `id, name, email (redacted here), authentication_token (redacted), first_name, username, account_type:"video", icp_segment:"mass", active_project_count, quiz_items{isAi, selectedStyle:"sketch", onboardingRole, onboardingProduct, onboardingComplete, onboardingIndustry, onboardingTeamSize, …}, admin_team_ids[], has_full_collaboration, is_confirmed, is_receiving_comment_notifications` |

## Storyboards

| Method & path | Notes |
|---|---|
| `GET /api/v2/storyboards/{id}` **O** | **The core payload** — full data model in doc 05. `frame_fields` and `frames` are **JSON-encoded strings** (double-encoded) |
| `GET /storyboards/{slug}.json` **S** | legacy/alt storyboard fetch |
| `GET /storyboards/{slug}/comments.json` **O** | comment model in doc 05 |
| `GET /storyboards/{id}/comments.json` **S** | |
| `GET /storyboards/{id}/audio.json` **O** | animatic audio track — `null` when none |
| `GET /storyboards/{id}/pdf_cover.json` **O**/`S` , `…/pdf_cover/{version}.json`, `…/pdf_footer_logo.json(+/{version}|/restore)` **S** | PDF branding customization |
| `GET /coverpages/{storyboard_id}.json` **S** | cover page data |
| `PATCH/POST /storyboards/{id}/archive.json`, `restore.json`, `archive_version.json` **S** | archive lifecycle |
| `POST /storyboards/{id}/status` **S** | status change |
| `GET /storyboards/{id}/share_recipients` **S** | |
| `GET /storyboards/{id}/mentionable_users.json` **S** | |
| `GET /storyboards/{id}/download`, `…/animatic/download`, `…/animatic/{…}` **S** | exports |
| `GET /storyboards/{id}/storyboard_password.json` , `…/storyboard_password/verify.json` **S** | password-gated sharing |
| `GET /storyboards/{id}/frames/{frameId}/download` **S** | single frame image |
| `PUT /api/storyboards/{id}/frame-order` (v1 spec) | |

## Frames & generation (see doc 07 for the full protocol)

| Method & path | Notes |
|---|---|
| `POST /api/frames/{frame_id}/frame_generation_revisions` **O** | start generation (`gc:` request id) |
| `GET /api/frames/{frame_id}/frame_generation_revisions/status?request_id=gc:…` **O** | poll |
| `PUT /api/frames/{frame_id}/frame_generation_revisions/{revision_id}/apply` **O** | apply revision to frame |
| `GET /api/frames/{frame_id}/frame_generation_revisions` **O** | per-frame revision history |
| `GET /api/storyboards/{id}/frame_generation_revisions` **O** | whole-board revision history |
| `POST /api/frames/{frame_id}/move` **S** | reorder |
| `PUT /api/frames/{frame_id}/peacock_preview/{preview_id}/insert` **S** | accept AI preview into frame |
| `DELETE /api/frames/{frame_id}/peacock_preview/{preview_id}` **S** | discard preview |

## Scripts

| Method & path | Notes |
|---|---|
| `GET /scripts/{slug}` , `/scripts/{slug}.json` **S** | script content |
| `GET/POST /scripts/{slug}/comments`, `…/comments/{id}`, `…/comments/anchors`, `…/comments/{id}/acknowledge.json` **S** | script comments (shared comment model, `anchor` = text position) |
| `GET /scripts/{slug}/mentionable_users.json` **S** | |
| `GET /scripts/{slug}/script_password.json` , `…/script_password/verify.json` **S** | |
| `GET /scripts/{slug}/share_recipients` **S** | |
| `GET /scripts/{slug}/print` **S** | |
| `GET /api/scripts/{id}/export` **S** | |
| `POST /api/scripts/{id}/agent_chat` **S** | AI agent chat (history via `agentChatApi`) |
| `POST /api/storyboards/{id}/agent_chat` **S** | same for storyboards |

## Comments (web routes)

Comments use the shared model (doc 05) with frame- or script-anchored ids; web routes under
`/storyboards/…/comments` and `/scripts/…/comments` (above).

## Notifications

| Method & path | Notes |
|---|---|
| `GET /api/notifications/unread_count` **O** | `{count}` |
| `GET /api/notifications/mark_all_read`, `archive_all_read` **S** | |
| `PATCH/POST /api/notifications/{id}/read`, `…/archive` **S** | |
| `GET /api/notifications/slack_connection?team_id={id}` **O** | `{"slack_connection":null}` |
| `GET /users/{id}/storyboard_notifications/{storyboard_id}.json` **O** | per-content notification prefs (also `script_notifications`, `project_notifications`) **S** |

## Imports (script/content ingestion) **S**

`POST /api/imports` · `POST /api/imports/preflight` · `POST /api/imports/auto_detect` ·
`POST /api/imports/auto_detect_file` · `POST /api/imports/breakdown` ·
`GET/DELETE /api/imports/{id}` · `POST /api/imports/{id}/detect_cast` ·
`POST /api/imports/{id}/integrate_cast`
Pipeline: upload → preflight → auto-detect format → breakdown → (cast detection) → integrate
into a storyboard/script. (Behaviors unobserved — see doc 10.)

## Uploads **S**

`POST /api/image_uploads` · `POST /api/custom_storage_uploads`
Direct browser uploads also go to Cloudinary (doc 08).

## Billing / subscription lifecycle (S + observed 2026-12-09)

`GET /api/me` · `POST /api/pause` (+ `POST /api/pause/{uid}`) · `POST /api/cancel`
(+ `POST /api/cancel/{uid}`) · `GET /api/billing/annual_upgrade_offers.json`

**Provider = Stripe** (confirmed live):
- `GET /api/billing/customer` **O** — Stripe customer (fetched on `/billing` + checkout)
- `GET /api/billing/plan/v2026_{plan}/{monthly|yearly}` **O** — plan detail for checkout
- `/billing` **O** — in-app plan page; "Get {Plan}" → `/checkout/v2026_{plan}/{monthly|yearly}`
- `GET /checkout/v2026_{plan}/{monthly|yearly}` **O** — **redirects to a Stripe-hosted
  payment link** `checkout.stripe.com/g/pay/cs_live_…` (live mode; promo "Apply",
  address-based tax, "Eligible for a refund" on the Stripe page). Frequency segment is
  required — bare `/checkout/v2026_solo` renders an "Invalid Plan" page.
- `/billing/stripe` **S** — Stripe-hosted customer portal; `/checkout/credits` **S** —
  AI token top-ups; `/checkout/hosted` **S**

## Team / subdomain / invitations (S + observed 2026-12-09)

`GET /api/teams/{id}` · `POST /api/subdomain/{team_id}` · `POST /api/subdomain/{team_id}/verify`
· `POST /settings/team/{team_id}/invite.json` — wire format **S**:
`{emails: JSON.stringify([...]), role, projects_with_access: [...]}`
· `GET /settings/team/{team_id}/invite/{membership_id}.json` **S**
· `GET /invitations/{id}/resend.json` · `GET /users/{id}`

## Settings pages (routes observed 2026-12-09; all 200)

Team scope: `/settings/team/manage` (Users), `/settings/team/general` (Settings),
`/settings/team/statuses`, `/settings/team/sharing` (sharing defaults),
`/settings/team/domain`, `/settings/team/usage`, `/settings/team/api` (API & Webhooks),
`/settings/team/connections` (Slack + MCP; item rendered only when
`BoordsConfig.McpVisible`).
Account scope: `/settings/account/profile` (Email & Profile), `/billing` (Billing),
`/settings/account/twofactor/new` (Security), `/settings/account/notification`
(Notifications), "Other Teams". (Sub-page contents: doc 11 §10.)

## Direct-download job API (server-side exports — doc 08) **S**

| Method & path | Notes |
|---|---|
| `GET /storyboards/{short_slug}/download?delivery=direct[&project=after_effects\|premiere_resolve]` | start job → `{data:{id, attributes:{email}}}` |
| `GET /storyboards/{short_slug}/download/{job_id}` | poll → `{data:{attributes:{status, url, filename, frames_done, frames_total}}}` |
| `DELETE /storyboards/{short_slug}/download/{job_id}` | cancel |
| `POST /storyboards/{short_slug}/download/{job_id}/email` | email the 24h link (keepalive; auto-fired on pagehide/timeout) |

## Public (unauthenticated) share routes — guest review **O**

Observed from a cookie-free (incognito) Chrome context, 2026-12-03:

| Method & path | Notes |
|---|---|
| `GET /s/{short_slug}` **O** | public review page (grid); `…/frame/{n}` = zoom, `…/player/{n}` = animatic — same route family as internal but no auth needed when sharing is enabled |
| `GET /s/{short_slug}.json` **O** | **public storyboard bootstrap** — sanitized payload (doc 05), no auth, no API key |
| `GET /storyboards/{short_slug}/comments.json` **O** | public comments (guests read; "no account needed") |
| `GET /coverpages/{storyboard_id}.json` **O** | public (guest fetch) |
| `GET /storyboards/{storyboard_id}/audio.json` **O** | public (guest fetch) |
| `GET /api/features/{owner_user_id}` **O** | fetched by the guest page with the **storyboard owner's** user id (feature context for the shared view) |
| `GET /p/{project_slug}` **O** | project share — redirects to `/login` when the project isn't shared (`share_enabled:false` on the demo) |

Password gating (static): `GET /storyboards/{id}/storyboard_password.json` +
`…/storyboard_password/verify.json`; same pair for scripts. `password_protected` flag in the
public payload (false on demo). Passphrase toggle is a paid feature (Solo badge in the share
modal).

## Auth (login/signup surface) **O/S**

| Method & path | Notes |
|---|---|
| `GET /login` **O** | sign-in: email + password, "Keep me signed in", "Forgot password?", **Sign in with Google** (OAuth) |
| `GET /signup` **S** | new account (onboarding flow — doc 02) |
| `GET /teams/join?token={invite_token}` **S** | team join via invite |
| `GET /resend_confirmation` **S** | email confirmation |
| `GET /billing/stripe` **S** | **Stripe-hosted billing page** (billing_alert CTA "Manage Payment Method" links here) — payment provider confirmed Stripe |
