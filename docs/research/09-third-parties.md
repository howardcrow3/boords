# 09 — Third-party stack

| Vendor | Role | Identifiers (public client ids) |
|---|---|---|
| **PostHog (EU)** | Product analytics, session recording, exception autocapture, surveys, feature flags | project token `phc_srXnTQCK6KgfMDlBuIFCqqZWnHtM57FC2iqJ3Xwtptl`; hosts `eu.i.posthog.com`, `eu-assets.i.posthog.com`, `eu.posthog.com/flags/?v=2`; recorder `posthog-recorder.js?v=1.363.4` |
| **New Relic** | Browser RUM | license `c46ecdfed7`, applicationID `14280620`, agent v1.324.1 (`js-agent.newrelic.com`), beacon `bam.nr-data.net`. Console warning 60: "Session Trace is not allowed" |
| **Rollbar** | JS error monitoring | bundled in app chunks (~400 references), separate from New Relic |
| **Intercom** | Support messenger | app `xek3kpfl`; `widget.intercom.io/widget/xek3kpfl`; Nexus pubsub WS (v0.21.0); `api-iam.intercom.io/messenger/web/ping`; `api.intercom.io`… console: "Launcher is disabled in settings or current page does not match display conditions" (disabled on the board view) |
| **Canny** | Feature requests | app `628ca0b2df91460b6aab8a6e` (`canny.io/sdk.js`, `api.canny.io/api/company/getDomainHashes`, `api/users/identify`); board: `boords.canny.io/feature-requests` |
| **FirstPromoter** | Referral marketing | key `q494om28`, domain `.boords.com` (`cdn.firstpromoter.com/fprom.js`) |
| **Rebound (Postmark)** | "Update your email" widget | `rebound.postmarkapp.com/widget/1.0` + `/check`; `window.ReboundSettings{publicToken (redacted), email, color, actionLabel, actionUrl}` |
| **Mux** | Video CDN/player | `image.mux.com` (see doc 08) |
| **Cloudinary** | Image storage/uploads | cloud `119876674577917`, preset `vguc8erz` (doc 08) |
| **Pusher** | Realtime | app `a84964187f05c611cee4` (EU) (doc 06) |
| **Filestack** | Media picker | vendor bundle (doc 08) |
| **browser-update.org** | Browser compatibility banner | `update.min.js`; app also ships its own `browser-update` chunk |
| **AWS** | S3 (`boords-assets.s3.eu-west-1.amazonaws.com` — example avatars), Lambda (animatic audio; unobserved protocol) | eu-west-1 |
| **Heroku** | Collab WS host | `boords-collab-production-{hash}.herokuapp.com` |
| **Stripe (inferred)** | Billing (checkout routes + pause/cancel/upgrade offers; provider unverified) | — |
| **OpenAI (observed in API)** | Image generation upstream | `provider:"openai"`, `resolved_model:"gpt-image-2.5-flare"` (doc 07) |
| **krea.ai (suggested)** | Alternative image style ("krea" preview) | unverified |

Marketing/docs: `boords.com` (Next.js) — `/docs/public-api`, `/docs/webhooks`,
`/docs/connections` (MCP-style "connect Boords to your AI app" — no API key needed),
`/pricing`, `/changelog`.
