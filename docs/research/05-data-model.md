# 05 — Data model

Field-level shapes from live payloads (2026-12-02 captures) + the v1 OpenAPI schemas
(32 component schemas: `team, project, storyboard, frame, frame_field, comment, script,
user, membership, invitation, library_asset, library_asset_folder, team_status,
sharing_settings, user_notification, webhook_endpoint, event, …`).

## Identity conventions

- **Dual ids**: numeric DB ids internally (team `1127811`, user `1128868`, storyboard
  `2531774`) + short **hashids** in URLs/public surface (team `7QFYdn7`).
- Projects: `slug` (`e5xxwk-demo-project`) + `share_slug` (`WQDNAqXIx`).
- Storyboards: `slug` (`oom8p1-alder-…`) + `short_slug` (`oom8p1`).
- Library assets & reference assets: UUIDs.
- Envelopes: JSON:API-ish on `/api/v2` + v1; plain objects on legacy `.json` routes.
- **Quirk (observed)**: `GET /api/v2/storyboards/{id}` returns `frame_fields` and `frames`
  as **JSON-encoded strings** (must be `JSON.parse`d a second time).

## Team

```
{ id: 1127811, hashid: "7QFYdn7", name, name_raw, logo_url,            // data: URI png
  plan_name: "Free", plan_slug: "v2026_free", is_trial, admin, admin_domain,
  quantity, is_shared_invite_token_enabled, shared_invite_token (redacted),
  scripts_enabled, max_users: 5 }
```

## Project

```
{ id: 1356243, name, slug, deleted_at, parent_id,                      // nesting via parent
  updated_at, description, created_at,
  share_slug, share_enabled, share_with_description, share_with_sub_projects,
  share_with_password, share_password (redacted), share_expires_at,
  template_id, is_admin, is_accessible,
  project_notification_preference: { project_id, watch_in_app, email_for_comments } }
```

## Storyboard — `GET /api/v2/storyboards/{id}` (core payload)

```
{ id, slug, name, parent_id, project_id,
  is_copying_frames, denormalized_frames,
  password, password_protected,
  frame_fields: "<json string>",      // see FrameField
  frames: "<json string>" }           // see Frame
```

v1 spec adds to `storyboard.attributes`: `status, custom_status, frame_aspect_ratio
("16x9" observed), cover_image_url, frame_ids, edit_url, public_url,
public_url_password_protected, sharing_settings, archived, created_at, updated_at`.

## FrameField

```
built-in:  { id: "reference", label: "Label", isEnabled: true }
custom:    { id: "Sh0tSz", icon: "camera", type: "dropdown", label: "Shot",
             options: [ { id: "extreme_wide", color: "blue", label: "Extreme wide" }, … ] }
```
Observed field set on the demo board (7): `reference` (built-in), `voiceover` (icon `mic`),
`direction` (icon `action`), `Sh0tSz` (Shot — dropdown: extreme_wide, wide_through_doorway, …),
`Ca5tLs` (Cast — dropdown: alex, sam, sarah, leo), `S0undF` (Sound), `SuperT` (Super).
Custom field ids use an obfuscating scheme (letters→digits: `S h0t S z`).
v1 spec `frame_field`: `{id, label, is_enabled, icon, type, multi_select, options}`.

## Frame (26 fields, observed)

```
{ id: 32287571, tmp_id, is_active, storyboard_id, sort_order,
  background_image_url, large_image_url, thumbnail_image_url,        // multi-res, peacock host
  layer_data: "{}",                                                  // composite layers
  status: "{\"type\":\"Approved\",\"updated_by\":\"Ruth (client)\"}", // JSON string!
  reference: "", direction: "", voiceover: "", note_4: "", note_5: "", note_6: "",
                                                            // denormalized field columns
  duration: 3500,                                                  // animatic timing (ms)
  // AI generation state:
  seed: 0,
  generator_preferences: "{\"style\":\"sketch\",\"camera\":\"wide shot\",\"prompt\":\"Wide shot of @[kitchen](asset:…)\"}",
  generator_processing, generator_sidekiq_worker_id,
  generator_processed_at, generator_error,
  image_is_processing, image_is_processed, image_status: "complete", error_message,
  field_data: "{\"Ca5tLs\":\"sarah\",\"S0undF\":\"Tape rips. Music in: …\"}" } // per-field values
```

v1 spec `frame.attributes` (13): `storyboard_id, number, external_reference, reference,
image_url, thumbnail_image_url, background_image_url, image_asset, status, field_data,
field_display, created_at, updated_at`.

## Frame generation revision (doc 07)

```
{ id: 3160565, type: "original" | "edit", thumbnail_url, large_url, position,
  created_at, locked, locked_at, locked_by,
  made_from: { version: 1, source: "example" | "generate", kind: "text",
               prompt, style, camera,
               mentioned_reference_assets: [ { asset_id, mention_handle } ],
               reference_asset_ids: [], reference_frame_ids: [] } }
frame holds: active_revision_id, pending_request_id
```

## Comment (shared storyboard/script)

```
{ id: 2528618, frame_id, storyboard_wide, script_id,
  anchor,                                              // script text anchor (null on frames)
  text, in_reply_to_comment_id, isTeamOnly, attachment,
  user: { id: null, name: "Ruth (client)", avatar },   // id null ⇒ non-account client user
  acknowledged_by, created_at, updated_at, content_updated_at,
  created_time_ago: "4 days", annotation, mentioned_user_ids: [], can_modify }
```

## LibraryAsset (JSON:API)

```
{ type: "library_asset", id: "{uuid}", links: { self },
  attributes: { project_id, team_id, image_url, thumbnail_url,
                file_size, file_type, filename: "Alex",
                mention_handle: "alex",                       // used in prompt @mentions
                alt: "Woman in her 30s with dark shoulder-length hair, wearing a rust jacket…",
                asset_type: "default",                        // seeded demo assets
                folder_id: "{uuid}", manual_position } }
```
12 demo assets (characters + locations + products: kitchen, sarah, product, box, …).
The `alt` descriptions are the textual reference the AI prompt system consumes.

## AI tokens (team)

See doc 02 — `{total_token_count, recurring_token_count, topup_token_count,
max_recurring_images, renewal_date(_label), credit_period(_label),
included_free_image_tokens, show_generator_upgrade_prompt, owner_plan_*, can_manage_billing}`.

## Account (`/account/me.json`)

```
{ id, name, email (redacted), authentication_token (redacted), active_project_count,
  first_name, username, account_type: "video", icp_segment: "mass",
  quiz_items: { isAi: "true", selectedStyle: "sketch", onboardingRole, onboardingStart,
                onboardingProduct, onboardingComplete, onboardingIndustry,
                onboardingTeamSize, onboardingNavigationPending },
  admin_team_ids, has_full_collaboration, is_confirmed, is_receiving_comment_notifications }
```

## Feature flag (per user)

`{ name, available: bool, cta?: { intent, recommended_plan, title, description } }`
(31 on Free — doc 02).

## Team status

5 statuses on the demo team (`can_manage: true`, `settings_url: /settings/team/7QFYdn7/statuses`);
categories per v1 spec: draft/in_progress/review_needed/changes_required/approved.

## User notification (v1 spec)

`user_notification` + `event` / `event_status` (activity feed; `status_change` payloads).

## Public guest storyboard (`GET /s/{short_slug}.json`) **O**

The unauthenticated review-page bootstrap (10.5KB on the demo; committed sample in
`evidence/boords-guest-storyboard.json`). A **sanitized subset** of the internal model —
note what is deliberately absent: no `generator_preferences`/`seed`/`layer_data`/
`background_image_url`/denormalized note columns, no team internals.

```
{ id: 2531774, document_name, slug, short_slug, permaslug, hashid,
  password_protected: false,
  public_url: "https://app.boords.com/s/oom8p1",
  has_watermark, has_premium_features, is_trial, context,
  version_name, version_number, version_count, newest_version, versions[],
  status: "review_needed",                        // category string (guest-visible)
  frame_aspect_ratio,
  has_frame_border, include_icons_in_pdf, include_frame_number_in_pdf,
  include_version_number, include_label_text_in_output,
  is_player_showing_subtitles, is_player_looping,
  logo_url, has_comments_enabled,
  preferences: { show_storyboard_duration: true },
  frame_fields: [ …real array, NOT double-encoded… ],
  project: { id, name, slug,
             owner: { type: "team", id, name, user_id, logo_url, role: "admin" } },
  frames: [ { id, large_image_url, thumbnail_image_url, storyboard_id,
              duration, group_id, status, reference, voiceover, direction,
              field_data } ] }                    // 12 slim frames
```

Guest page extra fetches (all 200, unauthenticated): `GET /storyboards/{short_slug}/comments.json`
(comment model as in the internal capture), `GET /coverpages/{id}.json`,
`GET /storyboards/{id}/audio.json`, `GET /api/features/{owner_user_id}`.
UI: "Made with" (Boords) badge, comments visible, "2 COMMENTS" threads with client/producer
users. `permaslug` = stable public slug (equals `short_slug` here; survives renames — the
client re-fetches `/s/{permaslug}.json` on realtime invalidation).
