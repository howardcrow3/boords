# 04 — Public API v1 (the documented integration surface)

Source: live OpenAPI 3.0.1 spec at `https://app.boords.com/openapi/latest.json`
(committed copy: [`evidence/boords-openapi.json`](../../evidence/boords-openapi.json),
fetched 2026-12-02; `info.title: "Boords Public API v1"`) + the public docs at
`boords.com/docs/public-api` (API is in **Beta**; **paid plans only**; endpoint count: **69**).

## Conventions

- **Base URL**: `https://app.boords.com/v1`
- **Auth**: `X-API-KEY: bap_…` (team keys from Settings → Team → API; Owner/Admin; optional
  expiry; shown once) + optional `X-API-CLIENT: <name>` (integration attribution in activity).
- **Envelope** (JSON:API-ish):
  - single: `{ "data": { "id", "type", "attributes": { … } } }`
  - list: `{ "data": [ … ], "meta": { "next_cursor": "…" } }`
- **Pagination**: `limit` (≤100, default 25) + `cursor`; `meta.next_cursor` present ⇒ more pages.
- **Incremental sync**: most list endpoints accept `updated_since` (ISO 8601).
- **Ids**: teams/projects/storyboards = short text ids (e.g. `t3n4xk`); frames/comments = numeric.
- **Rate limit**: **120 requests/min per key**; headers `X-RateLimit-Limit/-Remaining/-Reset`;
  429 ⇒ wait until `X-RateLimit-Reset`.
- **Errors**: `{ "error": { "code", "message" } }`; codes 400/401/403/404/422/429.
  422 on unknown dropdown option lists the valid options (writes never create options).

## Endpoints (69, by tag)

**Storyboards (8)**
`GET|POST /v1/storyboards` · `GET|PATCH /v1/storyboards/{id}` ·
`POST /v1/storyboards/{id}/duplicate` · `GET|POST /v1/storyboards/{id}/versions` ·
`PUT /v1/storyboards/{storyboard_id}/frame-order`
- Create with `frames[]` pre-populated (label + custom fields; server auto-creates field
  definitions and returns `meta.field_key_map`).

**Frames (6)**
`GET|POST /v1/storyboards/{storyboard_id}/frames` · `GET|PATCH|DELETE /v1/storyboards/{storyboard_id}/frames/{id}` ·
`PATCH /v1/storyboards/{storyboard_id}/frames/{id}/image` — attach image **by URL or base64**;
server re-processes to the storyboard's aspect ratio.

**Comments (11)**
`GET|POST /v1/storyboards/{sb}/comments` · `GET|PATCH|DELETE /v1/storyboards/{sb}/comments/{id}` ·
`GET|POST /v1/storyboards/{sb}/frames/{frame_id}/comments` ·
`GET|PATCH|DELETE /v1/storyboards/{sb}/frames/{frame_id}/comments/{id}` ·
`GET /v1/storyboards/{sb}/mentionable_users`

**Scripts (8)**
`GET|POST /v1/scripts` · `GET|PATCH /v1/scripts/{id}` · `GET /v1/projects/{project_id}/scripts` ·
`POST /v1/scripts/{id}/duplicate` · `GET|POST /v1/scripts/{id}/versions`

**Projects (5)**
`GET|POST /v1/projects` · `GET|PATCH /v1/projects/{id}` · `GET /v1/projects/{project_id}/storyboards`

**Teams (4)**
`GET /v1/teams` · `GET /v1/teams/{id}` · `GET /v1/teams/{team_id}/events` (activity feed;
status-change events carry `status_change{from,to}`) · `GET /v1/teams/{team_id}/statuses`

**Team memberships (4)**
`GET /v1/teams/{team_id}/memberships` · `PATCH|DELETE /v1/teams/{team_id}/memberships/{id}` ·
`POST /v1/teams/{team_id}/memberships/{id}/project_access`

**Invitations (4)**
`GET|POST /v1/teams/{team_id}/invitations` · `POST /v1/teams/{team_id}/invitations/{id}/resend` ·
`DELETE /v1/teams/{team_id}/invitations/{id}`

**Library assets (5)** / **Library asset folders (5)**
`GET|POST /v1/teams/{team_id}/library_assets{,/{id}}` · `PATCH|DELETE …/library_assets/{id}` ·
same shape under `library_asset_folders`

**Notifications (4)**
`GET /v1/notifications` · `GET /v1/notifications/unread_count` · `PATCH /v1/notifications/{id}` ·
`POST /v1/notifications/mark_all_read`

**Webhook endpoints (4)**
`GET|POST /v1/webhook_endpoints` · `PATCH|DELETE /v1/webhook_endpoints/{id}`
Events: `storyboard.updated`, `script.updated` (status changes + API-driven work).

**Me (1)**
`GET /v1/me`

## Domain semantics (spec + docs)

- **Frame fields** (`frame_fields`): each has `type: text|date|dropdown|checkbox`; dropdowns
  have `multi_select` + `options[{id,label,color}]`; built-in `reference` field always text.
  Writes: dates `YYYY-MM-DD`; dropdown by label (any case) or id (multi: array or
  comma-separated); checkbox `true|false`. Frame responses include `field_display`
  (readable text, e.g. `3 Nov 2026`, `Wide`, `Yes`); `frame.*` webhooks carry it too.
- **Statuses**: storyboards & scripts share one team status set; 5 categories —
  `null` (Draft), `in_progress`, `review_needed`, `changes_required`, `approved`.
  Responses include `status` (category) + `custom_status {id,name}`.
  Set via `status` (category value/label) or `status_id` (team status from
  `GET /v1/teams/{id}/statuses`); 422 on unknown id. New versions start Draft; duplicates keep status.
- **Roles/permissions**: Owner/Admin/Full access/Restricted. Read: all; create/edit:
  Owner/Admin/Full; comments: Owner/Admin; members/keys/webhooks: Owner/Admin.
