# 02 — Auth, configuration, and plan gating

## Auth mechanics (observed)

1. **Session**: cookie session on `app.boords.com` (Rails). The HTML shell embeds
   `window.BoordsConfig` (per-user, per-team) and inline state blobs.
2. **API header**: every `/api` request carries **`X-API-KEY`** set by RTK Query's
   `prepareHeaders` from the stored `AuthenticationToken`. The same per-account token is
   returned by `GET /account/me.json` as `authentication_token` (value redacted here).
   The header is shared with the public v1 API, which instead uses team-scoped
   `bap_…` keys (paid plans) + optional `X-API-CLIENT`.
3. **CSRF**: Rails `authenticity_token` meta tag (`csrf-param`/`csrf-token`), value redacted.
4. **Public v1 keys**: `bap_…`, created in Settings → Team → API, Owner/Admin only, optional
   expiry, shown once, tied to the user account (actions appear as their activity).

## `window.BoordsConfig` (observed keys; secrets redacted)

```
AiCouponId, FirstMonthCouponId, BrowserSmokeRuntime, DisableSessionRecording,
HasTemplates, HasStoryboardStatus, HasPurchasedCredits,
DefaultHost: "https://app.boords.com", ShareHost,
CollabWsUrl: "wss://boords-collab-production-d68243f9e7a4.herokuapp.com",
CloudinaryKey: "119876674577917", CloudinaryJsUploadPreset: "vguc8erz",
CloudinaryJsFolder: "hiwnseuoy",
mediaLambdaAudioEnabled: true,
LogoUrl, LoaderUrl, DroppyHandyGreyUrl,
Sale, IsDevelopment,
Rollout: { … }            // per-team feature rollout flags (below)
AuthenticationToken: …    // redacted
analytics: { identify: {…user…}, intercomCompanies: [ {…team…} ] }
Rollout, Rollout (see below)
```

Plus inline JSON state blobs: plan `{"type":"v2026_free","data":null}`,
`{"project_id":null,"teamId":null}`, `{"user_id":1128868}`, etc.
`window.ReboundSettings = { publicToken: (redacted), email, color, actionLabel, actionUrl }`.

## Rollout flags (server-side, observed — Free team)

`Newtrial: true, Framelimitexemption: false, Welcometemplate: true, Characters: true,
Twofactor: true, Credits: false, Runner: false, RunnerCanOptIn: true`
(`Runner` = unexplained internal feature.)

## Feature matrix (observed — `GET /api/features/{user_id}`)

JSON:API envelope; each feature `{name, available, cta?{intent, recommended_plan, title, description}}`.

**Available on Free:**
`activity_log, ai, animatics, comments, cast_detection, generator, pdfs, shareable,
chat_support, new_dashboard, shareable_project`

**Unlocked by plan "studio"** (cta.recommended_plan):
`branding, bulk_export, hide_watermarks, frame_fields, mp4, password_protection,
role_based_access, shared_invite_link, subdomain, twofactor, versioning, templates,
email_support, password_rotation, frame_timeline_edit, sharing_defaults`

Quota keys (undefined on Free, present as keys): `max_scripts, max_storyboards, max_users,
max_recurring_images`.

Notes: `twofactor` is plan-gated here even though the `Rollout.Twofactor` flag is true
(rollout = availability, feature = plan gate). `frame_fields` is studio-gated, yet the
Free-plan demo storyboard ships 7 fields (demo exception).

## Team permissions (observed — `GET /api/dashboard/team/{id}/permissions`)

```
{ team_id, hashid, heading, admin, is_lapsed, logo_url, projects: [],
  plan_name, plan_slug, is_trial, quantity,
  ai_text_assistant_enabled: true, ai_image_generator_enabled: true, scripts_enabled: true,
  actions: ["storyboards.create","storyboards.rename","storyboards.move","storyboards.delete",
            "projects.create","projects.move","projects.rename","projects.delete",
            "team.view","team.manage","team.billing"],
  is_own_team: true, is_personal: false, is_free_plan: true }
```

## AI token economy (observed — `GET /api/tokens/{team_id}`)

```
{ total_token_count: 8, recurring_token_count: 0, topup_token_count: 8,
  max_recurring_images: 0, renewal_date: null, credit_period: "free",
  credit_period_label: "free credits", included_free_image_tokens: 8,
  show_generator_upgrade_prompt: false,
  owner_plan_name: "Free", owner_plan_slug: "v2026_free",
  owner_subscription_status: "active", owner_is_free: true, owner_is_trial: false,
  can_manage_billing: true }
```

Free plan = **8 one-time image tokens**. One generation cost 1 (count 8→7 observed live;
deducted at POST time, before the job completes).
