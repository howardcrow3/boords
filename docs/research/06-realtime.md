# 06 — Realtime

Two independent systems (plus third-party Intercom, ignore for reproduction).

## Pusher (presence + comments + frame notifications)

- Endpoint: `wss://ws-eu.pusher.com/app/a84964187f05c611cee4` (EU), client **pusher-js 7.0.6**.
- **Server-side channel auth** (observed): `POST /pusher` (Rails) with form body
  `socket_id={sid}&channel_name={channel}` →
  `{ auth: "{app_id}:{hmac}", channel_data?: "{\"user_id\":…, \"user_info\":{…}}" }`.
  `channel_data` is the **presence payload** (user_id + user_info{name, avatar_url as
  data-URI png}) for presence channels.
- Handshake observed: `pusher:connection_established`
  (`{socket_id, activity_timeout:120}`) → `pusher:subscribe` (one per channel) →
  `pusher_internal:subscription_succeeded` (presence channels echo the presence hash:
  `{presence:{count, ids, hash}}`).

### Channel families (8, all entity-scoped — static)

```
presence-team-{teamId}
presence-storyboard-{storyboardId}
presence-script-{scriptId}
private-storyboard-comments-{storyboardId}
private-storyboard-member-comments-{storyboardId}
private-storyboard-frames-{storyboardId}
private-script-comments-{scriptId}
private-script-member-comments-{scriptId}
```

### Subscriptions observed live

- Dashboard page: `presence-team-1127811` (1 member online: the user).
- Storyboard page / editor: `presence-team-1127811`, `presence-storyboard-2531774`,
  `private-storyboard-member-comments-2531774`, `private-storyboard-frames-2531774`.

### Semantics (observed + inferred)

- **presence-\***: who's online on team/storyboard/script (hash of user_info).
- **private-*-comments-\***: comment create/update events (incl. from client users).
- **private-storyboard-frames-\***: frame state events (edits by other users; generation
  completion likely too). **Note**: in the single-user generation run, completion arrived via
  HTTP polling (doc 07) — no WS frame was observed for the job itself; the frames channel
  matters for multi-user sync.
- The app re-auths channels on every page load (4× `POST /pusher` per board view).

## Yjs collaboration (script co-editing)

- `BoordsConfig.CollabWsUrl = wss://boords-collab-production-d68243f9e7a4.herokuapp.com`
  (Heroku app `boords-collab-production-{hash}`).
- Yjs is bundled (`Y.Doc` in the vendor chunk). Bundle error string:
  `COLLAB_WS_URL must be set for production script collaboration` ⇒ the collab WS is used
  for **scripts** (live co-editing), not for the storyboard frame canvas.
- (The storyboard canvas has no realtime co-editing observed; frame state syncs via the
  Pusher frames channel + REST.)

## Intercom (third party)

`wss://nexus-websocket-a.intercom.io/pubsub/{token}?X-Nexus-New-Client=true&X-Nexus-Version=0.21.0`
— `nx.Subscribe` (`{"eventName":"nx.Subscribe","nx.Topics":["*"]}`), `nx.UserPresence`,
`nx.Ping`/`ACK`. Messenger app id `xek3kpfl`. Not part of the product surface to reproduce.
