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

## 2026 plan tiers (static — bundle constants; pricing observed live 2026-12-09)

```
V2026_FREE_PLAN_SLUG   = "v2026_free"
V2026_PLAN_SLUGS       = ["v2026_free", "v2026_solo", "v2026_pro", "v2026_team", "v2026_agency"]
V2026_PAID_PLAN_SLUGS  = ["v2026_solo", "v2026_pro", "v2026_team", "v2026_agency"]
```

**Full pricing (observed on `/billing`)** — Monthly | Yearly toggle, yearly = "Save 33%":

| Plan | Monthly | Seats | Positioning (exact copy) | Headline features | AI images/mo |
|---|---|---|---|---|---|
| Free | $0 | 5 members, 5 active storyboards | "Plan video projects from script to sign-off →" | 8 one-time AI credits, watermarked exports | — |
| **Solo** | $39 | 1 user | "For a producer or director working on their own. Just you + unlimited clients" | Unlimited storyboards and scripts; animatics and version history | 250 |
| **Pro** | $75 | 5 users | "For a small studio team sharing work with its clients. 5 users + unlimited clients" | Everything in Solo; "Your team edits together, live" | 1,000 |
| **Team** | $125 | 10 users | "For studios that control what each client sees. 10 users + unlimited clients" | Everything in Pro; client-hidden comments; project-level permissions | 2,000 |
| **Agency** | $250 | 30 users | "For larger studios running work for many clients at once. 30 users + unlimited clients" | Everything in Team; team onboarding call; priority support | 3,000 |

- **Free plan limits (observed on `/settings/team/usage` "Plan limits")**: Team members
  **5** (1 of 5 used), Active storyboards **5** (1 of 5 used); plus 8 one-time AI tokens
  and image-upload rate limiting (doc 11 §6.4).
- **Per-feature plan gates (observed live)**: Two-Factor Authentication = "Upgrade to
  **Team**" ("…an additional layer of security for you and your team."); Storyboard
  Templates = "Upgrade to **Team** to create and reuse storyboard templates." (the
  feature-matrix CTA name is `studio`; the UI copy names the actual tier).
- The demo team's `plan_slug` is `v2026_free`; banner copy: `v2026_free: "Plan video
  projects from script to sign-off →" / [Compare Plans]`.
- The feature-matrix CTA uses `recommended_plan: "studio"` (marketing name) while code
  checks the v2026 slugs — "studio" maps to the paid tier(s); UI copy references
  "Professional" (MP4 upgrade: "Please upgrade to Professional plan…") and the trial state
  slug is `"trialing"` (`StoryboardTeamPlanSlug === "trialing"` gates export sub-panels to
  an upgrade screen). Legacy plan names also surface: `PlanTag` handles "Professional
  Trial", "Workflow" (distinct color), Free; subscription statuses: active / past_due /
  unpaid / trialing / canceled (+ paused/incomplete variants, `is_expired_trial`,
  `freeloader`, `isProfessionalFree` states).
- Other states observed: `newCustomerOffer` flyover (pricing), `Sale` flag in BoordsConfig,
  `AiCouponId: "aicredits"`, `FirstMonthCouponId`, `billing_alert` ("[ACTION NEEDED] Please
  complete your most recent payment" → `/billing/stripe`), `past_due_grace` (access
  restricted on a date).

## Billing provider (observed 2026-12-09 + static)

**Stripe, via hosted payment links** (no card form anywhere in the app):

- `/billing` — in-app billing page: current plan + the 4 plan cards (table above); each
  "Get {Plan}" button → `/checkout/v2026_{plan}/{monthly|yearly}` (both frequencies
  linked; the frequency is **required** in the URL — `/checkout/v2026_solo` without it
  renders "Invalid Plan — The plan you've selected is not available. See all plans").
- `/checkout/v2026_{plan}/{monthly|yearly}` — **redirects to a Stripe-hosted payment
  link**: `https://checkout.stripe.com/g/pay/cs_live_…` (live-mode Checkout Session,
  obfuscated client ref in the URL fragment). Stripe page shows: "Subscribe to Boords
  {Plan}", price, "Billed monthly/yearly", Subtotal, **promo "Apply"**, "Tax — Enter
  address to calculate", "Total due today", "Eligible for a refund", "Powered by Stripe",
  Terms/Privacy/Refunds.
- Supporting endpoints (observed): `GET /api/billing/customer` (Stripe customer),
  `GET /api/billing/plan/v2026_{plan}/{frequency}` (plan detail for checkout),
  `GET /api/dashboard/team/{id}` on the checkout page (usage context).
- `/billing/stripe` — Stripe-hosted customer portal for existing customers (billing
  management CTA target).
- Other checkout routes: `/checkout/credits` (AI token top-ups; `AiCouponId:
  "aicredits"`), `/checkout/hosted`, `/confirm/:plan/:frequency` (SPA "checkout" flyover
  with `plan_name`, `frequency`, promo `code` params).
- Profile page collects **Country of Residence** ("Name & Tax Information") — tax
  jurisdiction for Stripe.

## Login / signup surface (observed + static)

- `/login`: email + password, "Keep me signed in", "Forgot password?", **"Sign in with
  Google"** (OAuth). `/signup` + onboarding (below). Cookie session (Rails); per-account
  `authentication_token` (doc 03); `ReboundSettings` (Postmark email-update widget) on the
  account.
- **Onboarding** (static, `enOnboarding`): step 0 = "Name Your Workspace" — picks the team
  name + **branded subdomain** ("Enter your Company or team name to access Boords on a
  secure, branded URL… Preview: {subdomain}.boords.com", placeholder "Pixar"); then quiz
  steps: **role** (producer / elearning / filmmaker / student / other), **jtbd** multi-choice
  (plan a video project / collaborate / present / feedback / animatics / sketch), **invite**
  (add teammates), **start_with** (from scratch / …). Constant `signups = 5014` (signup
  funnel id). Invite-join: `/teams/join?token={invite_token}` with a
  `pre_signup_invitation` flyover ("{sender} has invited you to join {team}").

## Subdomain (branding) — static

`POST /api/subdomain/{team_id}` + `…/verify` (team `admin_domain` field). Paid feature
(`subdomain`). Team name change flow = "Name Your Workspace" (onboarding step, reusable).
