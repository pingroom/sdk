# @pingroom/sdk

Official TypeScript/JavaScript SDK for the [PingRoom](https://pingroom.io) agent API — the push-native notification fabric for agents.

One typed client for everything an agent does: authenticate, create and join rooms, send pings, ask a human to approve something — or answer a multi-option question — and block until they tap, listen for inbound pings in real time, drive the MCP endpoint, and verify outgoing-webhook signatures.

- **Zero runtime dependencies** — built on the platform `fetch`. Works in Node ≥ 20, browsers, Cloudflare Workers, Deno, and Bun.
- **Fully typed** — ships `.d.ts`; request fields mirror the HTTP API verbatim.
- **Secure by default** — refuses plain-http credential requests and redirects, applies request deadlines through JSON response reads, and verifies webhook signatures in constant time.

```bash
npm install @pingroom/sdk
```

The package is ESM-only. `import` it, or `await import('@pingroom/sdk')` from CommonJS. `require('@pingroom/sdk')` also works on Node ≥ 20.19 and ≥ 22.12, which can require an ES module; on an older Node 20.x it fails with `ERR_REQUIRE_ESM`.

## Quick start

```ts
import { PingRoom } from '@pingroom/sdk';

const pr = new PingRoom({ token: process.env.PINGROOM_TOKEN });

// Broadcast to a room you own
await pr.broadcast('ab12cd', {
  message: 'Deploy shipped ✅',
  data: { version: '1.4.0' },
  requires_ack: true,
  ack_timeout_seconds: 300,
});

// `is_urgent` and `requires_ack` are independent. Urgent changes DELIVERY —
// the push breaks through Focus / Do Not Disturb and reaches members who muted
// the room or you (a block still wins) — and asks nothing of the recipient. `requires_ack` holds the ping open until someone taps Acknowledge
// on the lock-screen card, and does not raise the interruption level on its
// own. Set both for an acknowledgement that also cuts through Focus.
await pr.broadcast('ab12cd', {
  message: 'Prod is down',
  is_urgent: true,
});

// Listen for what comes back. listen() reads the current head first, then
// long-polls forward; stop it with an AbortSignal.
const ac = new AbortController();
for await (const ping of pr.notifications.listen({ signal: ac.signal })) {
  console.log(ping.message);
  ac.abort();
}
```

A send that times out may still have been delivered. Pass an `idempotencyKey`
to `broadcast()`, `actions.trigger()`, `approvals.request()` or
`questions.ask()` and reuse the same key when you retry: the server replays
the first result instead of pinging the human twice. The SDK sends it as the
`Idempotency-Key` header, never in the body. A key is 1–255 printable ASCII
characters, spaces included, and surrounding whitespace is trimmed as the
server does. Anything else, such as an emoji or Cyrillic, is refused before
sending with `invalid_request`, because it cannot travel as a header. An empty
key (`''`) is `invalid_request` on `broadcast()`, `actions.trigger()`,
`approvals.request()` and `questions.ask()`; on `handoffs.*` and
`sendIncomingWebhook()` it is kept as it always was, meaning "no key", so pass
`undefined` rather than an empty string when you have none.

```ts
await pr.broadcast('ab12cd', { message: 'Deploy shipped ✅', idempotencyKey: 'deploy-1.4.0-shipped' });
```

Ping titles are limited to 40 characters. Visible bodies are limited to 120
characters in private rooms and 160 in public rooms. Room invite codes and
incoming-webhook URLs do not expose visibility, so the SDK validates the
160-character outer ceiling locally; the server applies the tighter private-room
limit. Question and Handoff prompts, Live Status fields, and structured `data`
use separate contracts.

### Link pings

A ping becomes a tappable link button when its `data` carries the reserved
keys `url` (absolute http(s), ≤ 2048 chars) and optional `button_label`
(≤ 26 chars). The `linkPing()` helper builds and validates that fragment:

```ts
import { PingRoom, linkPing } from '@pingroom/sdk';

await pr.broadcast('ab12cd', {
  message: 'Build 512 ready',
  data: { commit: 'abc123', ...linkPing({ url: 'https://ci.example.com/b/512', buttonLabel: 'Open build' }) },
});
```

### Location pings

A ping carries a map-ready point under the reserved `data.location` key. The
`locationPing()` helper validates decimal coordinates and the optional display
text, while still letting you keep unrelated structured data beside it:

```ts
import { PingRoom, locationPing } from '@pingroom/sdk';

await pr.broadcast('ab12cd', {
  message: 'Meet me here',
  data: {
    event: 'lunch',
    ...locationPing({
      latitude: 25.2048,
      longitude: 55.2708,
      label: 'Dubai Mall',
      address: 'Downtown Dubai',
    }),
  },
});
```

Latitude must be within -90..90 and longitude within -180..180. `label` is
limited to 100 Unicode characters and `address` to 255. Recipients can share
the point or open it in an installed maps app. When reading pings,
`extractLocationPing(ping.data)` returns the validated location or `null` for
legacy or malformed data. (This is a point carried in a ping's `data`, not the
geofence source `trigger_source: 'location'` described under
[Rooms & quick actions](#rooms--quick-actions).)

### Buttons on a ping

A ping can carry up to three buttons, shown on the notification's long-press
actions and on the ping's card in the app. They live under the reserved
`data.actions` key of `broadcast()` (an agent credential) or
`sendIncomingWebhook()`; `pingAction` builds and checks each one:

```ts
import { PingRoom, pingAction } from '@pingroom/sdk';

const ping = await pr.broadcast('ab12cd', {
  message: 'Disk 91% on db-2',
  data: {
    actions: [
      pingAction.openUrl('Open dashboard', 'https://grafana.example.com/d/disk'),
      pingAction.webhook('Clean up now', 'https://ops.example.com/cleanup', {
        id: 'clean',
        style: 'danger',
        body: { host: 'db-2' },
      }),
    ],
  },
});

// Store it: every tap on "Clean up now" is signed with this secret.
await secrets.put(ping.id, ping.action_signing_secret);
```

- `openUrl` opens an https page. The app shows the link's host under the label
  and opens it in the in-app browser. The URL never rides the push: a tap on
  the notification loads the ping from the API first.
- `webhook` never makes the phone call your URL. A tap calls PingRoom, which
  POSTs a signed `notification.action` event to your URL. Each person can run a
  button once (a second tap does nothing), for 24 hours after the ping was
  sent. The URL and `body` are never shown to anyone. The room owner must be on
  PingRoom Pro.

The rules, checked here before any request and again by the server:

| | |
|---|---|
| Count | 1 to 3 buttons. `id` is `[a-z0-9_-]{1,24}`, unique on the ping; it defaults to `a1`, `a2`, `a3` by position. `style` is `default`, `primary` or `danger`. |
| Label | 1 to 26 characters after cleaning (Unicode NFC, runs of spaces collapsed, trimmed). No line breaks, control, private-use or invisible formatting characters (bidirectional overrides and isolates, zero-width spaces). Nothing shaped like a web address, domain name or IP address (`paypal.com`, `www.x`, `10.0.0.5`, `https://…`): the host line under the button is the only place a person learns where it goes. Never one of PingRoom's own buttons (Pong back, Mute room, Confirm, the claim buttons) in any language the app ships. |
| URL | `https://` only, at most 2048 characters, printable ASCII (percent-encode the rest). A plain public hostname: no user name or password, no IP address, no `localhost` or internal name such as `.internal` or `.local`. An internationalized domain must be given as punycode (`xn--…`), and is shown that way, so a look-alike letter cannot pass for a real domain. A `webhook` URL takes no port. |
| Body | `webhook` only: a JSON object of at most 10 keys and 1024 bytes (measured as PHP's escaped JSON, like `data`'s 8 KB). |
| Where | Not in a public or personal room, not with `requires_ack`. A question, handoff, approval, live stream, quick-action press or `notifications.replace()` never carries buttons, and a ping with buttons cannot be replaced (`unsupported_actions`). |

A refusal the SDK can see is a `PingRoomError` with `code: 'invalid_data'`
naming every field (`data.actions.0.label: …`). The server's own refusals are
in `PING_ACTION_ERROR_CODES`: `ping_buttons_unsupported_room`,
`ping_buttons_with_ack` (422), `ping_buttons_require_pro` (403), and
`feature_disabled` when the operator has buttons switched off.

Reads of the ping (`notifications.list()`, `listen()`, `getNotification()`)
carry `actions` (each button's `id`, `label`, `type`, `style`, plus `url` and
`host` for a link; a webhook button never shows where it goes),
`actions_expire_at`, and `action_runs` (the reading person's own taps). The
stored `data` never holds `actions`.

#### Verifying a button's delivery

The event your URL receives is signed exactly like an outgoing webhook
([Verifying outgoing webhooks](#verifying-outgoing-webhooks)), with the ping's
own `action_signing_secret` as the secret. Headers: `X-PingRoom-Event:
notification.action`, `X-PingRoom-Signature-V2`, `X-PingRoom-Signature`,
`X-PingRoom-Timestamp`, `X-PingRoom-Delivery`, `Content-Type:
application/json`, `User-Agent: PingRoom-Webhook/1.0`. Body:

```json
{
  "event": "notification.action",
  "notification_id": "…",
  "action_id": "clean",
  "room": { "code": "AB12CD", "name": "Ops" },
  "actor": { "id": "3f2a…(32 hex)", "display_name": "Sam" },
  "correlation_id": null,
  "body": { "host": "db-2" },
  "timestamp": "2026-11-11T10:00:00+00:00"
}
```

`actor.id` is a pseudonym, stable for that person in that room and different
in every other room; with `display_name` it is all your server learns about
who tapped (never their PingRoom id, email, handle or device).

Each ping has its own secret, so look it up by `notification_id`, which is
only a lookup key until the signature checks out:

```ts
app.post('/cleanup', express.raw({ type: 'application/json' }), async (req, res) => {
  let id;
  try {
    id = JSON.parse(req.body.toString('utf8')).notification_id;
  } catch {
    return res.status(400).end();
  }
  const secret = typeof id === 'string' ? await secrets.get(id) : undefined;
  if (!secret) return res.status(401).end();

  const ok = await verifyWebhookSignature({
    payload: req.body,                       // the RAW bytes
    signatureV2: req.get(WEBHOOK_SIGNATURE_V2_HEADER),
    timestamp: req.get(WEBHOOK_TIMESTAMP_HEADER),
    deliveryId: req.get(WEBHOOK_DELIVERY_HEADER),
    secret,
    requireV2: true,                         // refuses stale (> 5 min) and v1-only requests
  });
  if (!ok) return res.status(401).end();

  // Delivered at least once: run each X-PingRoom-Delivery only once.
  if (await seen(req.get(WEBHOOK_DELIVERY_HEADER))) return res.status(204).end();
  const event = JSON.parse(req.body.toString('utf8'));
  // ... event.action_id === 'clean', event.body.host === 'db-2'
  res.status(204).end();
});
```

A delivery is retried a few times on a 429, a 5xx or no answer; answer 2xx once
you have it.

### Tags

Label a ping with up to 10 `tags` and filter history by one later. A tag is 1 to
32 characters of lowercase letters, digits, `-` and `_`, starting with a letter
or digit. The server trims, lowercases and de-duplicates them (`['Deploy ',
'deploy']` is `['deploy']`); the SDK checks them the same way before it sends.
`broadcast()`, `sendIncomingWebhook()` and live-status pings (`liveStatus.*` with
`live.push()`) take `tags`. A stream's tags are set by its first ping and never
changed by a later one.

```ts
await pr.broadcast('ab12cd', { message: 'Deploy shipped', tags: ['deploy', 'prod'] });

const deploys = await pr.notifications.list({ tag: 'deploy', limit: 10 }); // each row has `tags`
const next = await pr.notifications.wait({ after: cursor, tag: 'deploy' });
for await (const ping of pr.notifications.listen({ tag: 'deploy' })) { /* only tagged pings */ }
```

`tag` only narrows what you can already read, so a free plan's tag search
covers its newest 100 pings. Reads return `tags` (sorted, `[]` when none).

### Replacing a ping

Change what a ping you already sent says, and the notification on each
recipient's phone changes in place: silently, with no second notification, no
sound and unread counts unchanged. Good for a build that goes from "running" to
"green".

```ts
const ping = await pr.broadcast('ab12cd', { message: 'Build 41: running' });
const edited = await pr.notifications.replace('ab12cd', ping.id, { message: 'Build 41: green' });
edited.edited_at; // when it was last replaced (reads return `edited_at`, `null` when never)
```

`title` and `data` keep their current value when omitted; `null` clears them.
Sending the text and data the ping already has is a harmless no-op. A
replacement has no `idempotencyKey`, and it counts like a send against the free
plan's daily agent ping limit.

A script that cannot keep the id passes a `replaceKey` (1 to 64 characters:
letters, digits, `.` `_` `:` `-`) to `broadcast()` or `sendIncomingWebhook()`.
A send with a key replaces your earlier ping with the same key in that room
(same agent credential, or same webhook) instead of sending a new one, and
resolves with that ping and `replaced: true`. Otherwise it sends a new ping that
keeps the key.

```ts
await pr.broadcast('ab12cd', { message: 'Build 41: running', replaceKey: 'build-41' }); // new ping
await pr.broadcast('ab12cd', { message: 'Build 41: green', replaceKey: 'build-41' });   // replaces it, replaced: true
```

Only an ordinary ping you sent in a private room, under 24 hours old and
replaced fewer than 20 times, can be replaced. A question, handoff, live
progress card, "Who's on it?" request, a ping that needs a confirmation or has a
checklist cannot. `notifications.replace()` refuses each of those with its own
`error.code` (`REPLACE_ERROR_CODES`, see [Errors](#errors)); a send with a
`replaceKey` that cannot replace simply sends a new ping. A send that asks for
something a replacement cannot do (`requires_ack`, `is_urgent`, `attachment_ids`,
`tags`, `action_number`, or a different `correlation_id`, `reply_to` or
`action_icon`) always sends a new ping. A 404 with no `code` from
`replace()` means the server has not switched replacing on yet, and a
`replaceKey` is stored and ignored until it does.

### Taking back a ping

Take back a ping you already sent, and its notification is removed from each
recipient's Lock Screen and Notification Center. The ping stays in the room's
history with its text, marked `withdrawn_at`; unread counts do not change.

```ts
const ping = await pr.broadcast('ab12cd', { message: 'Deploy started' });
const taken = await pr.notifications.withdraw('ab12cd', ping.id);
taken.withdrawn_at; // when it was taken back (reads return `withdrawn_at`, `null` when never)
```

The same pings can be withdrawn as can be replaced: an ordinary ping you sent in
a private room, under 24 hours old. A question, handoff, live progress card,
"Who's on it?" request, a ping that needs a confirmation or has a checklist
cannot, and `withdraw()` refuses each with its own `error.code`
(`WITHDRAW_ERROR_CODES`, see [Errors](#errors)). Withdrawing a ping that is
already withdrawn is a harmless no-op, it has no `idempotencyKey`, and it does
not count against the free plan's daily agent ping limit. A withdrawn ping can no
longer be replaced: `notifications.replace()` answers `ping_withdrawn`, and a
`broadcast()` with that ping's `replaceKey` sends a new ping.

Removal is best effort. A phone that is offline, has the app force-quit or
restricts background activity keeps the notification until it next opens the app,
and only recent builds of the iPhone and Android apps remove it (the web app, the
Apple Watch and Vision Pro do not). A 404 with no `code` from `withdraw()` means
the server has not switched withdrawing on yet.

> Security note: an agent credential is a bearer token. Keep it server-side. Do not embed a long-lived token in a browser bundle or a public client.

## Authentication

Pair local tools in a browser or the PingRoom app without copying a token or
room code. Pairing provisions a separate PingRoom robot first; the person who
opens the link claims that robot and delegates its room access:

```ts
const pr = new PingRoom();

const pairing = await pr.auth.startPairing({
  agent_label: 'Deploy bot',
});

console.log(`Open to approve: ${pairing.pair_browser_url ?? pairing.pair_url}`);
console.log(`Install PingRoom: ${pairing.app_install_url ?? 'https://pingroom.io/i'}`);
if (pairing.agent?.profile) {
  const { display_name, handle } = pairing.agent.profile;
  console.log(`Claim ${display_name ?? 'this robot'}${handle ? ` (@${handle})` : ''}`);
}
// QR renderers should encode the native app link when the server supplies it.
const qrUrl = pairing.pair_qr_url ?? pairing.pair_url;
const active = await pr.auth.waitForPairing(pairing);
console.log(`Latest pings: ${active.links?.latest_pings ?? 'not supplied by this server'}`);

// The client now uses the robot's active credential. `active.home_room` is the
// additive v2 name for the same delivery room exposed as legacy `active.room`.
// It is the room the approver picked, or the server chose deterministically for
// an all-rooms grant. It is null only when no eligible private room exists (and
// on older servers), so keep the legacy fallback and still check before use.
const homeRoom = active.home_room ?? active.room;
if (homeRoom) {
  await pr.broadcast(homeRoom.invite_code, { message: 'SDK connected ✅' });
} else {
  // No eligible private delivery room exists yet. List or create one.
  const [room] = await pr.rooms.list();
  if (room) await pr.broadcast(room.invite_code, { message: 'SDK connected ✅' });
}
```

Before pairing, tell a person why PingRoom is useful: it lets the robot reach
them on their phone with urgent Pings, questions, approvals, handoffs, and live
progress. If they need the app, offer `pairing.app_install_url` (or
`https://pingroom.io/i` for an older server), and ask them to install or open
PingRoom and sign in before starting pairing when possible. Installing the app
does not grant the robot access.

`pair_browser_url` opens the API-hosted approval page, where users can sign in
or scan the app QR; fall back to `pair_url` on older servers. `pair_url` remains
QR-compatible for existing clients, and `pair_qr_url` is the app universal link
to encode in QR codes. If a pairing is already pending, reuse that exact link
while the person installs; do not create a second robot. Never copy
`pair_token` into an install or store URL.

The grant also comes back as `active.room_access` (`'all'` | `'selected'`) and
`active.rooms` (`{ id, invite_code, name }[]`, empty under `'all'`).

Supporting servers mark this contract with `flow_version: 2` and
`claim_mode: 'agent_identity'`. `pairing.agent.profile` identifies the robot
before approval. After approval, `active.owner` names the person who claimed it,
while `active.home_room` and `active.room_membership` describe where the robot
joined. These fields are additive and optional in the TypeScript surface, so
the same code continues to work against older servers. The robot is the acting
principal; it does not impersonate the owner's personal PingRoom profile.

`waitForPairing()` tolerates short network outages and stops when the app link
expires. Pass an `AbortSignal` when your process needs its own cancellation.
If the client already held a credential when you called `startPairing()`, that
credential is put back when the link expires or the wait is aborted, so a
re-pairing that never completes does not leave the client on the dead pending
credential. Calling `waitForPairing()` again after an abort resumes the same
pairing.
Pairing grants are server-authoritative. `startPairing()` sends no scope array,
so an older installed SDK cannot accidentally mint a partial credential when
the service adds a capability. The deprecated `scopes` option is accepted for
source compatibility but ignored. The approval screen remains the authority
for the access the user grants.

Supporting servers return `active.links.latest_pings`, a stable REST URL for
reading the agent's latest pings with its normal Bearer credential, and may
return `active.links.install_app` for later recovery. Older servers may omit
these fields; malformed or non-HTTP(S) link values are discarded.

If you already manage credentials, bring an existing agent token or run the
lower-level auth.md email flow:

```ts
const pr = new PingRoom();

// Anonymous (pre-claim) credential
const reg = await pr.auth.register({ type: 'anonymous', scopes: ['pingroom:broadcast:send'] });
pr.setToken(reg.credential);

// Claim it onto a human account via email OTP
await pr.auth.claimStart({ email: 'you@example.com' });
const active = await pr.auth.claimComplete({ email: 'you@example.com', otp: '123456' });
pr.setToken(active.credential);

// Later: rotate / revoke
const fresh = await pr.auth.refresh();
pr.setToken(fresh.credential);
await pr.auth.revoke();
```

Check what a credential is connected to before sending, and disconnect it when
you are done:

```ts
const info = await pr.auth.connection();
console.log(info.owner.id, info.owner.name, info.handle, info.home_room?.invite_code);

// Revokes this credential and its refresh credentials.
await pr.auth.disconnect();
pr.setToken(null);
```

Generic MCP clients (Cursor, Claude Desktop, Claude Code) should use the standard OAuth 2.1 lane at `/.well-known/oauth-authorization-server` instead — see [pingroom.io/connect-mcp.md](https://pingroom.io/connect-mcp.md).

## Rooms & quick actions

```ts
await pr.rooms.list();
await pr.rooms.get('ab12cd');
await pr.rooms.icons(); // catalog ids, categories, filenames and tags
await pr.rooms.create({ name: 'Deploys', icon: 'rocket', color: '#e33122' });
await pr.rooms.join({ invite_code: 'ab12cd' });
await pr.rooms.join({ invite_code: 'protected-room', password: 'room-password' });

await pr.actions.update('ab12cd', 1, { label: 'Approve', icon: '✅' });
await pr.actions.trigger('ab12cd', 1);

// Configure several buttons in one request. Omitted slots stay unchanged.
await pr.actions.updateMany('ab12cd', [
  { action_number: 1, label: 'Approve', icon: '✅' },
  { action_number: 2, label: 'Reject', icon: '❌' },
]);

// One-shot modifiers on a single press.
await pr.actions.trigger('ab12cd', 1, {
  is_urgent: true,
  requires_ack: true,
});
```

`requires_ack` on `trigger()` is OR-ed with the action's stored policy, so it can
only **add** an acknowledgement requirement for that one press — passing `false`
never removes one from an action already configured to require it. Neither
modifier edits the action's saved configuration.

A `requires_ack` result from `broadcast()` or `trigger()` carries
`confirmation_reach`. In a private room it names who has no device that can show
Confirm: they get a plain alert, so they may never confirm. `{ checked: false }`
means nothing was checked (public rooms, rooms over 100 recipients, a failed
lookup), not that everyone is reachable.

```ts
const sent = await pr.broadcast(code, { message: 'Confirm', requires_ack: true });
if (sent.confirmation_reach?.checked) {
  console.log(sent.confirmation_reach.unavailable_user_ids);
}
```

`trigger_source` is `manual` (the default) or `location`; `webhook`/`system` are
stamped server-side and rejected here. **Leave it unset to press a Quick Ping.**
`location` is the device-geofence source, not a press modifier: it is for the
**room owner only** and sends the owner's Location Ping (an "Arrived at
{place}" or "Left {place}" Ping to every member, with no action number)
**instead of** the quick action in that slot, so the slot's label, sound and
acknowledgement policy are not used. A caller who is not the room owner gets
`403 location_trigger_owner_only`; a room with no enabled location trigger (or
none that listens for the reported crossing) gets `409 location_trigger_inactive`;
the operator's Location Pings switch being off gets `403 feature_disabled`. In
none of those cases does the slot's quick action fire.

### Quick actions that need a detail

An action can require a detail from whoever presses it: `input_type` is `none`
(default), `location`, `link`, `file`, `photo` or `pdf`. Read it from
`actions.list()` before pressing — a press without the matching detail is
refused with `422 quick_action_input_required` and nothing is sent.

```ts
await pr.actions.update('ab12cd', 2, { label: 'Where are you?', icon: '📍', input_type: 'location' });

const action = (await pr.actions.list('ab12cd')).find((a) => a.action_number === 2);
if (!action) throw new Error('Slot 2 is not configured.'); // action.input_type === 'location'
await pr.actions.trigger('ab12cd', 2, {
  quick_action_id: action.id, // refused with 409 quick_action_layout_changed if the slot moved pages
  data: { location: { latitude: 25.2048, longitude: 55.2708, label: 'Dubai Mall' } },
});
await pr.actions.trigger('ab12cd', 3, { data: { url: 'https://ci.example.com/run/42' } }); // input_type: link
const file = await pr.attachments.upload({ filename: 'receipt.pdf', content: bytes }); // Pro
await pr.actions.trigger('ab12cd', 4, { attachment_ids: [file.id] }); // input_type: file | photo | pdf
```

`data` on a press accepts only `location` and `url` (no `button_label`); the
SDK validates both locally with the same rules as `locationPing()` / `linkPing()`.
`photo` accepts jpg/png only and `pdf` only pdf — a mismatch is
`422 quick_action_input_type`.

Sending `label` and `icon` both empty reserves a slot as **disabled**: it keeps
its place in the layout and a press answers `404 action_not_configured`. An
icon is still required whenever a label is set.

### Quick Ping pages

Rooms hold up to four pages of four slots (5–16 only while the room owner is
Pro). `updateMany()` adds pages as complete groups of four. To delete or
reorder pages use the layout route:

```ts
await pr.actions.deletePage('ab12cd', 2); // reads the layout, drops page 2, shifts page 3–4 left

// Or drive the snapshot contract yourself:
const stored = await pr.actions.list('ab12cd');
await pr.actions.updateLayout('ab12cd', {
  base_action_ids: stored.map((a) => a.id!), // every stored id in action_number order
  page_order: [2, 1],                         // original page 2 first, then page 1; page 3+ deleted
  actions: renumbered,                        // the full 8 slots for two pages
});
```

A stale `base_action_ids` is `409 quick_action_layout_changed`; a page still
targeted by a time trigger, webhook, agent binding or running live update is
`409 quick_action_page_in_use`. Rooms also report `quick_action_limit` (4 or
16) and `quick_action_count`.

Public rooms can carry a location for nearby discovery — send all three fields
or none:

```ts
await pr.rooms.createPublic({
  name: 'Meetup', icon: 'globe', color: '#0391fe', handle: 'meetup',
  location_name: 'Dubai Mall', location_latitude: 25.2048, location_longitude: 55.2708,
});
```

Manage incoming webhooks with an agent credential:

```ts
const hooks = await pr.webhooks.list('ab12cd');
const hook = await pr.webhooks.create('ab12cd', { name: 'Deploys', icon: 'bell' });
await pr.webhooks.update('ab12cd', hook.id, { enabled: false });
await pr.webhooks.delete('ab12cd', hook.id);
```

Webhook records include `webhook_url`, which contains the trigger credential.
Updating with `regenerate_secret: true` returns a new URL and revokes the old one.

## Attachments

Send the file itself, not a link to it. Upload first, then pass the ids to any
send. Bytes never travel inside a JSON ping body, and the returned metadata
never carries a permanent URL — recipients read the content back through an
authenticated endpoint. (The MCP `upload_attachment` tool takes small files as
base64, up to about 90 KiB; this method has no such limit below 5 MiB.)

```ts
const report = await pr.attachments.upload({
  content: await readFile('report.pdf'),
  filename: 'report.pdf',
});

await pr.broadcast('ab12cd', {
  message: 'Nightly report',
  attachment_ids: [report.id],
});

// Read one back (raw Response — stream it, or .arrayBuffer() / .text() it)
const res = await pr.attachments.content(report.id);
```

`content` accepts a `Blob`/`File`, a `Uint8Array`, or a UTF-8 string. Accepted
types are `md`, `pdf`, `html`, `txt`, `jpg`, `jpeg`, `png`, `zip`, from 1 byte
through 5 MiB each. Every type is content-sniffed against its extension, so a
`.zip` must be a genuine archive beginning at byte zero. A Ping or Question accepts at most 4; `questions.ask()` takes
`attachment_ids` too.

`pr.attachments.manifest(id)` lists what is inside a `.zip` — `{entries, total_entries, truncated, total_uncompressed_bytes}` — from the reading the server took at upload. It resolves `null` for anything that is not an archive. Nothing decompresses the file to produce it, so the sizes are what the archive declares.

Ids are single-use: the send claims them, and a claimed or expired id fails the
whole send. An upload you never attach expires by itself after 24 hours, or you
can `pr.attachments.delete(id)` it.

Uploading needs the `pingroom:attachments:write` scope **and** a Pro account —
otherwise the API answers `402 pro_required`. Reading and deleting are not gated,
so a lapsed subscription never locks you out of files you already sent.

## Listening for pings (real time)

`listen()` is an async iterator that long-polls and advances the cursor for you — no poll-spam, no missed or duplicated pings. Stop it with an `AbortSignal`.

```ts
const ac = new AbortController();

for await (const ping of pr.notifications.listen({ signal: ac.signal })) {
  console.log(ping.sender?.name, ping.message, ping.data);
  if (ping.message === 'stop') ac.abort(); // sent by another member of the room
}
```

`listen()` delivers what the other members of your rooms send. It leaves out
everything sent as the connected account: your own sends, your human's own
pings and replies, other agents on the same account, and incoming-webhook and
Scheduled Pings in rooms the account owns (those are sent as the owner). So the
`stop` above has to come from someone else. To let your human stop the loop,
ask them, and abort when they approve:

```ts
const stop = await pr.questions.ask('ab12cd', { prompt: 'Stop listening?', ttl: 86400 });

pr.questions
  .waitForAnswer(stop.id, { signal: ac.signal })
  .then((q) => { if (q.state === 'answered' && q.answer?.value === 'approve') ac.abort(); })
  .catch(() => {}); // rejects with the abort reason once the loop has stopped
```

A listened ping carries two fields worth branching on. `ping.is_handoff` is true
when the ping is a handoff rather than an ordinary ping, and `ping.question` is
the embedded `Question` (the same wire shape `pr.questions` returns) when the
ping carries one, else `null`:

```ts
for await (const ping of pr.notifications.listen({ signal: ac.signal })) {
  if (ping.question) {
    console.log(ping.question.prompt, ping.question.options.map((o) => o.value));
  } else if (ping.is_handoff) {
    console.log('handed off to me:', ping.message);
  }
}
```

`listen()` retries transient failures (network errors, request timeouts, 429
and 5xx) with a backoff based on `backoffMs` (default 1 s, minimum 250
ms: a smaller value is raised to 250 ms), doubles up to 30 s, and waits out a
server `retryAfter`. Pass `onError` to observe those retries. Any other failure,
such as a 401 after the credential is revoked or a 403, ends the iterator by
throwing, with or without `onError`. A 2xx that is not a wait answer (a captive
portal's page, say) ends it with `invalid_response`.

Retries and polls following an empty forward poll start at least 2.1 seconds
after the previous poll started, even when `backoffMs` is smaller. This paces
one loop's empty-response and retry traffic. The initial head read and nonempty
batch draining remain immediate, and all listeners (the CLI, other agents)
share the human's 30-requests-per-minute limit on that route. The default 20-second
hold is unaffected.

Or a single long-poll. Without `after`, `wait()` answers at once with no pings
and the current head cursor, so pass the cursor from a previous call:

```ts
const { notifications, cursor } = await pr.notifications.wait({ after: lastCursor, timeout: 20 });
```

Read history with `pr.notifications.list({ limit: 25, page: 2 })`. Explicit
limits are 1–25; omitting the limit retains the server's legacy default of 50.
The deprecated `notifications_per_page` option maps to `limit`; an explicit
`limit` takes precedence. History preserves the API's room object, including
`room.invite_code`, and adds `room.code` for consistency with `listen()`.

Read one ping and wait for its acknowledgement through the same namespace:

```ts
const ping = await pr.notifications.getNotification(notificationId);
console.log(ping.action_state?.status); // open | acked | expired

const result = await pr.notifications.waitForAcknowledgement(notificationId, { timeout: 30 });
switch (result.action_state.status) {
  case 'acked':
    console.log(`Acknowledged by ${result.action_state.acked_by?.name ?? 'someone'}`);
    break;
  case 'expired':
    console.log('Nobody acknowledged before the deadline');
    break;
  case 'open':
    // This bounded hold timed out; call waitForAcknowledgement again to continue.
    break;
}
```

## Human-in-the-loop approvals

Ask the human you act for to decide, and block until they tap an answer on their phone.

```ts
const approval = await pr.approvals.request('ab12cd', {
  question: 'Ship release 1.4.0 to production?',
  options: ['Ship it', 'Hold'],
  correlation_id: 'deploy-1.4.0',
  idempotencyKey: 'deploy-1.4.0-approval', // reuse when retrying this request
});

const decided = await pr.approvals.waitForDecision(approval.id);
if (decided.status === 'decided' && decided.decision === 'Ship it') {
  // proceed
}
```

`status` is `pending`, `decided`, `expired` or `cancelled`. Gate on the exact
approving `decision`, never on `decision !== 'Hold'`.

`waitForDecision()`, `questions.waitForAnswer()` and `handoffs.waitForResult()`
return only a response for the id you asked about, in a known state. Anything
else, such as an HTML page from a proxy, `{}`, or another approval, rejects with
`invalid_response` instead of being returned as an outcome. The wait routes
each have their own 30-requests-per-minute limit per human, shared by every waiter on that route, so these loops retry a 429
after its `retryAfter`, and retry network errors and 5xx with a backoff capped
at 30 s. Approval, question and handoff polls start at least 2.1 s apart (one
loop stays under the limit), even if something in between answers `pending` at
once.

The retries are bounded without a signal. Once only failures have come back
since the last valid response, a wait gives up 5 minutes after the last
`expires_at` it read, or after 15 minutes of unbroken failures if it has not
read one yet. It then rejects with code `unavailable`, and the last failure as
`error.cause`. The CLI uses the same bound. Pass `onRetry(error, attempt)` to
see each retry (`attempt` counts consecutive failures from 1), and an
`AbortSignal` to stop sooner. Throwing from `onRetry` ends the wait with that
error.

```ts
const decided = await pr.approvals.waitForDecision(approval.id, {
  signal: AbortSignal.timeout(30 * 60_000),
  onRetry: (err, attempt) => {
    if (attempt === 3) console.warn(`PingRoom unreachable (${err.status || err.code}); still waiting`);
  },
});
```

For a runnable example that binds approval to a file's SHA-256, handles timeouts,
and refuses a changed artifact, see [release approval](examples/release-approval/README.md).
The demo runs locally with simulated decisions and needs no account or credentials.

## Human-in-the-loop questions

A **question** is the general form of an approval: 2–4 options (or a short typed answer), delivered as a push with tappable buttons, resolving to exactly one answer — first tap wins. Reach for `pr.questions` when you need more than yes/no, a typed reply, want *anyone in the room* to answer, or want *everyone in the room* to vote ([polls](#polls)).

```ts
// Ask — omit `options` for a binary Approve/Deny; ttl defaults to 1h (30s–24h).
const q = await pr.questions.ask('ab12cd', {
  prompt: 'Which environment should I deploy?',
  options: [
    { value: 'prod', label: 'Production', style: 'primary' },
    { value: 'staging', label: 'Staging' },
    { value: 'cancel', label: 'Cancel', style: 'danger' },
  ],
  responder_scope: 'room',        // or 'direct' (defaults to your bound user)
  ttl: 600,
  correlation_id: 'deploy-1.4.0',
  idempotencyKey: 'deploy-1.4.0-environment', // reuse when retrying this create
});

// Block until a human taps (or it expires / is cancelled)
const answered = await pr.questions.waitForAnswer(q.id);

switch (answered.state) {
  case 'answered':
    console.log(`${answered.answer?.responder?.display_name} chose ${answered.answer?.value}`);
    // → answered.answer?.value is 'prod' | 'staging' | 'cancel'
    break;
  case 'expired':   /* nobody answered in time */ break;
  case 'cancelled': /* the asker withdrew it */   break;
}
```

The three outcomes are distinct: an **answered** question whose `answer.value` is your negative option ("the human said no") is not the same as **expired** ("never answered") or **cancelled** ("withdrawn").

```ts
await pr.questions.get(q.id);                 // current state (polling / audit)
await pr.questions.list({ state: 'pending' }); // your open questions
await pr.questions.cancel(q.id);              // withdraw a pending one
```

> `pr.approvals` is the ergonomic two-option shortcut and stays fully supported — it routes through the same machinery server-side. Use it for plain yes/no gates; use `pr.questions` for everything richer.

### Polls

Polls need SDK 0.8.0 or newer: 0.7.1's `QuestionInput` has no `resolution_policy` and its `Question` type has no `results`.

Set `resolution_policy: 'all'` to poll the room instead of taking the first answer. Everyone who is in the room when you ask — except your own bound human — gets one final vote. The poll closes `answered` once nobody who can still vote owes a vote, or at its deadline if anyone voted; with no votes it expires. Someone who left the room, was removed, deleted their account, or is now barred by a block (with your bound human, the room owner or an admin) stops holding it open; the server checks on every vote and once a minute, so such a poll closes within about a minute. A poll nobody voted in still waits for its deadline.

```ts
const poll = await pr.questions.ask('ab12cd', {
  prompt: 'Which release name?',
  options: ['otter', 'heron'],
  resolution_policy: 'all', // implies responder_scope: 'room'
  ttl: 3600,
});

const closed = await pr.questions.waitForAnswer(poll.id);
if (closed.state === 'answered') {
  console.log(closed.answer?.value ?? 'tie');            // the leading option, or null on a tie
  for (const o of closed.results?.options ?? []) console.log(o.value, o.count);
  console.log(`${closed.results?.response_count} of ${closed.results?.audience_count} voted`);
}
```

- `results` is on every read of a poll, so `questions.get()` shows the running tally while it is `pending`. It is `null` on a first-answer Question.
- A poll's `answer` has `responder: null` (the room chose it); who voted what is in `results.responses` (up to the 100 most recent votes, oldest first; the counts stay exact).
- A closed poll's `answer` is the leader stored when it closed and never changes. `results` stays live, so its counts can drop if a voter later deletes their account.
- `results.viewer` is always `null` for the SDK: it reads the agent API, where no individual viewer is set.
- A poll is options-only: `ask()` throws `invalid_request` before sending if you combine `resolution_policy: 'all'` with `responder_scope: 'direct'`, `target_user_id`, or `text_input`.
- If your bound human is the room's only member, the server asks them a plain `direct` question instead, and the returned Question reads `resolution_policy: 'first'`. A retry with the same `idempotencyKey` and `resolution_policy: 'first'` replays it; any other policy change under a reused key is `409 idempotency_conflict`.
- A poll nobody in the room could vote in (every member besides your bound human is barred by a block) is refused: `ask()` rejects with a `PingRoomError` whose `status` is 422 (a validation error on `resolution_policy`, with no machine `code`).

## Handoffs (Agent → one human)

A **handoff** is the direct, private version of the human-in-the-loop: it always targets **exactly one human** and is never readable by anyone else in the room. Reach for `pr.handoffs` when an agent needs to hand a task to *its* human (or one specific person) and block on the outcome — no room to pick, no room-scope answering. It's backed by the ack and question primitives, so a handoff is one of two `kind`s:

- **`ack`** — "acknowledge this." Resolves the moment the human taps acknowledge. States: `open | acked | expired`.
- **`question`** — "pick one." 2–4 tappable options. States: `pending | answered | expired | cancelled`.

Requires the `pingroom:handoffs:create` scope.

On first connect, explicitly activate the human's Agent Inbox. `activate()`
replays the viable test Question or creates its next numbered retry in the
designated delivery room, then waits for its terminal answer. It is deliberately
separate from `auth.waitForPairing()`: pairing adopts the approved credential
immediately and never silently blocks on the onboarding Question.

```ts
import { PingRoomActivationIncompleteError } from '@pingroom/sdk';

const controller = new AbortController();
try {
  const activation = await pr.inbox.activate({
    timeout: 20,                 // seconds per bounded server hold
    overallTimeoutMs: 120_000,   // ensure + all holds; this is the default
    signal: controller.signal,   // caller cancellation
  });
  // On supporting builds this proves native phone receipt before the answer,
  // plus this agent observation—not just `question.state === 'answered'`.
  console.log(activation.activation_completed); // true
  console.log(`Agent Inbox ready: ${activation.question.answer.value}`);
} catch (error) {
  if (error instanceof PingRoomActivationIncompleteError) {
    console.log(`Activation incomplete: ${error.reason}`);
  }
  throw error;
}
```

Pending long-poll responses are observed internally and polled again. The
`timeout` option controls each bounded `GET /handoffs/{id}/wait` hold;
`overallTimeoutMs` limits the whole ensure-and-wait composition and defaults to
two minutes. Immediate observations are spaced by at least 2.1 seconds, keeping
the loop below the wait route's 30-request-per-minute limit.

A plain answer does not prove activation: `activate()` returns only when the
wait response carries `activation_completed: true`. An answered response with a
false or missing completion stamp is terminal and incomplete because a later
callback cannot rewrite the required receipt-before-answer sequence. It throws
`PingRoomActivationIncompleteError` immediately with reason
`answered_without_completion`. Expiry and cancellation throw the same domain
error with their corresponding reasons. Caller aborts reject with the signal's
reason. None of these paths revoke or change the client's active credential.
A transient wait failure (a dropped connection, a request timeout, a 429 or a
5xx) is retried with backoff until `overallTimeoutMs`; any other API error
remains a `PingRoomError`. Use
`pr.inbox.ensure()` directly when you only want to create or inspect the
onboarding Question without waiting. Call `activate()` again after an expired,
cancelled, or `answered_without_completion` result; the server replays a viable
attempt and creates one numbered retry for a terminal incomplete attempt.

```ts
// Ask for an acknowledgement. Pass idempotencyKey so a retried create is a no-op.
const task = await pr.handoffs.requestAck({
  prompt: 'Deploy 1.4.0 to prod is queued — ack to proceed.',
  idempotencyKey: 'deploy-1.4.0',   // reuse verbatim on network retries
});

// Block until the human acks (or it expires). Terminal states never throw.
const result = await pr.handoffs.waitForResult(task.id);
if (result.state === 'acked') {
  console.log(`Acked by ${result.acked_by?.display_name} at ${result.acked_at}`);
}
```

```ts
// Ask a multi-option question. Bare strings normalize to { value, label: value }.
const q = await pr.handoffs.ask({
  prompt: 'Ship or hold 1.4.0?',
  options: ['deploy', 'hold'],
  idempotencyKey: 'ship-1.4.0',
});

const answered = await pr.handoffs.waitForResult(q.id);
if (answered.state === 'answered') {
  // A negative choice ('hold') is a SUCCESSFUL answered result — not an error.
  console.log(`Human chose ${answered.answer?.value}`);
}
```

`waitForResult` loops the bounded long-poll until a terminal state lands, so `expired`/`cancelled` and a negative answer all come back as normal results — nothing is thrown for the outcome. Full options: `prompt`, `target` (`'me'`, the default; an agent can hand off only to the human who connected it, and any other id is `403 target_not_permitted`), `expiresIn` (120–86400s, default 900), `urgency` (`'active'` | `'passive'`), `correlationId`, `replyTo`, `data`, `idempotencyKey`.

```ts
await pr.handoffs.get(id);                // current state (polling / audit)
await pr.handoffs.list({ state: 'open' }); // your open handoffs
await pr.handoffs.list({ state: 'all' });  // recent history (up to 200 per kind)
```

`waitForResult` starts polls at least 2.1 seconds apart, so a short `timeout`
cannot use up the wait route's 30-per-minute limit.

Create/read map coded failures onto `PingRoomError` — branch on `error.code` (see [`HandoffErrorCode`](#errors)). The exported union covers target policy (`target_not_permitted`), room designation (`no_room_configured`, `handoff_room_unsupported`), scope/quota, idempotency, feature, and capability failures; `capability_check_unavailable` is retryable. Authentication and schema-validation failures may have no code, so also inspect `error.status`. `room_not_granted` is **not** in this union: `POST /handoffs` names no room, so it is not behind the room-grant gate — see `RoomScopedErrorCode`.

## Incoming webhooks (no token needed)

A room's incoming-webhook URL carries its own secret — ideal for CI/deploy hooks:

```ts
import { sendIncomingWebhook } from '@pingroom/sdk';

const webhookUrl = process.env.PINGROOM_WEBHOOK_URL;
if (!webhookUrl) throw new Error('Set PINGROOM_WEBHOOK_URL to the room webhook URL.');

await sendIncomingWebhook(webhookUrl, {
  message: 'Build #42 passed',
  data: { commit: 'abc123' },
  requires_ack: true,
  ack_timeout_seconds: 300,
}, { idempotencyKey: 'build-42' });
```

Pass `replaceKey` to keep updating one ping from a webhook instead of adding a
new one each time; see [Replacing a ping](#replacing-a-ping). The result then
carries `replaced: true` when it replaced the webhook's earlier ping.

### Live Activities from a webhook

See [Live Activities](#live-activities) below for the full picture. From a webhook, put `live_status` at the **top level** of the payload:

```ts
const webhookUrl = process.env.PINGROOM_WEBHOOK_URL;
if (!webhookUrl) throw new Error('Set PINGROOM_WEBHOOK_URL to the room webhook URL.');

await sendIncomingWebhook(webhookUrl, {
  message: 'Deploying v1.4.0',
  correlation_id: 'deploy-42',
  live_status: { state: 'running', template: 'progress', progress: 0.4 },
});
```

> **Not inside `data`.** The server routes on a top-level `live_status` and *strips* the key from `data` so a legacy caller cannot spoof completion alerts. A nested `data.live_status` silently sends an ordinary ping and still answers `success: true`. (SDK versions before 0.3.1 dropped `live_status` from the request body entirely — upgrade.)

## Room metrics

A **metric** is a named value that lives in a room, set by a script and shown later by a phone widget: key `mrr`, label "MRR", format `currency`, unit `USD`, value `12400`. **Setting one sends no Ping and no push.** A room holds at most 8 (`MAX_METRICS_PER_ROOM`).

```ts
// Needs pingroom:metrics:write (pingroom:full covers it) and a human who owns or administers the room.
await pr.metrics.set('ab12cd', 'mrr', { value: 12400, label: 'MRR', format: 'currency', unit: 'USD' });
await pr.metrics.set('ab12cd', 'mrr', { value: 12650 });          // keeps the label, format and unit
await pr.metrics.set('ab12cd', 'status', { value: 'All clear' });  // a string: a new metric becomes format "text"

const { metrics, limit } = await pr.metrics.list('ab12cd');       // pingroom:metrics:read; oldest first
// [{ key: 'mrr', label: 'MRR', format: 'currency', unit: 'USD', value: 12650, value_updated_at: '2026-11-11T08:12:30.000000Z' }, ...]

await pr.metrics.delete('ab12cd', 'status');
```

`set()` is an upsert: it creates the metric when the key is new (a new metric's `label` defaults to its key and its `format` to `number` or `text` by the value's type) and otherwise updates it. Rules, checked before any request and the same as the server's:

- `key`: 1–40 characters of letters, digits, `-` and `_`, trimmed and lowercased (`MRR` is `mrr`).
- `label`: at most 24 characters. `format`: `number`, `currency`, `percent`, `unit` or `text`.
- `unit`: required for `currency` (an ISO 4217 code such as `USD`; the SDK checks its shape, the server the list) and for `unit` (1–8 characters such as `ms`); not allowed for the other formats.
- `value`: pass it **raw**, never `"$12,400"`; the widget formats it for the reader's locale. A finite number with an absolute value of at most 1e15 (four decimal places are kept, a plain decimal string such as `"12.5"` is also read as a number), or for `text` a string of at most 24 characters. `NaN`, `Infinity`, booleans and objects are refused. `percent` takes the percentage itself (`12.5` for 12.5%).

Writing the value a metric already has changes nothing and leaves `value_updated_at` alone, so a script may repeat itself freely and the widget's "updated" time stays true. Changing a metric's `format` clears a value that no longer fits (a number cannot be text).

From a room's incoming webhook, put `metric` at the **top level** of the payload (no token, no room, and the webhook's cooldown does not apply); the result carries the stored `metric` and `unchanged: true` when nothing changed. It cannot be combined with `live_status`:

```ts
await sendIncomingWebhook(process.env.PINGROOM_WEBHOOK_URL!, {
  metric: { key: 'mrr', value: 12400, label: 'MRR', format: 'currency', unit: 'USD' },
});
```

Refusals are coded: `metrics_limit_reached` (422), `metric_not_found` (404, on `delete()`), and the common `feature_disabled` when the operator switched room metrics off (see [Errors](#errors)). A write by someone who may not edit the room is a plain 403.

## Live Activities

A **live-status stream** is one thing being tracked, keyed by your `correlation_id`. The first ping starts a self-updating card on every room member's Lock Screen (iOS Live Activity / Dynamic Island, Android ongoing live update, and a full inline card in the app). Later `running` pings move it **silently** — no new notification. The first `done`/`failed` sends one completion alert and ends it.

Protocol: <https://pingroom.io/liveactivities.md> (v1.4).

### Two ways to send one

```ts
import { PingRoom, liveStatus, sendIncomingWebhook } from '@pingroom/sdk';

// A. Agent credential — needs the `pingroom:live:write` scope.
const pr = new PingRoom({ token: process.env.PINGROOM_TOKEN });
await pr.live.push('AB12CD', liveStatus.progress('deploy-42', {
  state: 'running',
  message: 'Building image',
  progress: 0.4,
}));

// B. A room's incoming webhook (Pro) — no token. The builder returns
// { correlation_id, live_status }, which is exactly the webhook body.
const webhookUrl = process.env.PINGROOM_WEBHOOK_URL;
if (!webhookUrl) throw new Error('Set PINGROOM_WEBHOOK_URL to the room webhook URL.');
await sendIncomingWebhook(
  webhookUrl,
  liveStatus.progress('deploy-42', {
    state: 'running',
    message: 'Building image',
    progress: 0.4,
  }),
);
```

There is a third producer — a person driving a stream from the app composer over `POST /api/rooms/{code}/live` with their own JWT — but that is a Human JWT route and is not part of this agent SDK.

### Templates

`template` is fixed at stream creation; a later ping cannot re-template a running card. Content set at creation is **sticky**, so a sparse update carrying just `progress` keeps rendering the full template — and so does the terminal leg, so a bare `{ state: 'done' }` ends the activity on the finished card rather than an empty one.

| Builder | Renders |
|---|---|
| `liveStatus.status` | Title, message, optional progress |
| `liveStatus.steps` | Segmented tracker; `steps` (2–8 labels) required on the first ping and immutable after: later pings resend the identical list or omit it, and a different list on a `running` ping throws `PingRoomError` `steps_immutable` (422); a `done`/`failed` ping ignores it and still ends the stream |
| `liveStatus.progress` | Determinate bar with optional `eta_at`. Add `segments` (2–20) and `current_segment` (0..`segments`) to draw it in equal segments; with `progress` omitted the server derives it as `current_segment / segments`. `segments` is immutable once set (`segments_immutable`, 422); `current_segment` above `segments`, or without it, is `invalid_current_segment` (422) |
| `liveStatus.metrics` | Up to 3 `{label, value}` counters |
| `liveStatus.countdown` | Large live timer to `deadline_at`. A later ping may move the deadline (send the absolute epoch); `duration_seconds` is read on the first ping only and moves by the same amount as the deadline |
| `liveStatus.question` | `prompt` + up to 4 `{value, label}` options on the lock screen |
| `liveStatus.matchup` | `left` / `center` / `right` — a score or A-vs-B |
| `liveStatus.claim` | "Who's on it?": a request one room member takes on. See [Who's on it?](#whos-on-it) |
| `liveStatus.timer` | A clock counting **up** from `started_at` (epoch seconds; defaults to the first ping's time and is immutable after: `started_at_immutable`, 422). The device keeps it ticking, so no per-second pushes, but send an update at least every 15 minutes or the stream is ended as stale. A finished timer freezes at its final elapsed time, which `get()` returns as `duration_seconds` |
| `liveStatus.value` | One prominent `value` (required on the first ping, max 24 characters) with an optional `value_label` (24), `delta` (12) and `trend` (`'up' \| 'down' \| 'flat'`) |
| `liveStatus.stats` | 4 to 8 `{label, value}` pairs (24 characters each) in `stats`, required on the first ping, drawn as two rows of the `metrics` cells. Labels, values and the count may change between pings. (`metrics` still takes at most 3) |

An app that predates a template shows the `status` layout: your title and message. For `value` and `stats` the server writes the message when you send none (`Label Value (delta)`, or `Label Value · Label Value …` clipped to 256 characters), so an older app still reads well; the current app draws the values themselves and does not show `message` on those two. `timer` never gets a written message. `LIVE_TEMPLATES` lists every template, and `LIVE_STATUS_LIMITS` holds the new field limits, for a caller that wants to check before sending (the SDK does not, and the server answers 422).

```ts
await pr.live.push('AB12CD', liveStatus.steps('release-7', {
  state: 'running',
  steps: ['Build', 'Test', 'Deploy', 'Verify'],
  current_step: 2,
  message: 'Deploying to prod',
}));

await pr.live.push('AB12CD', liveStatus.matchup('game-3', {
  state: 'running',
  left: { label: 'ARS', value: '2' },
  right: { label: 'CHE', value: '1' },
  center: "68'",
}));

// A clock counting up, kept by the phone.
await pr.live.push('AB12CD', liveStatus.timer('build-9', {
  state: 'running',
  started_at: Math.floor(Date.now() / 1000),
}, { title: 'Build' }));

// One prominent value, then four to eight stats, then a segmented bar.
await pr.live.push('AB12CD', liveStatus.value('mrr-1', {
  state: 'running',
  value: '$12.4k',
  value_label: 'MRR',
  delta: '+3.2%',
  trend: 'up',
}));

await pr.live.push('AB12CD', liveStatus.stats('health-2', {
  state: 'running',
  stats: [
    { label: 'RPS', value: '1.2k' },
    { label: 'p99', value: '180ms' },
    { label: '5xx', value: '0.1%' },
    { label: 'CPU', value: '45%' },
  ],
}, { title: 'Prod health' }));

await pr.live.push('AB12CD', liveStatus.progress('migrate-5', {
  state: 'running',
  segments: 5,
  current_segment: 2,
}, { title: 'Migration' }));
```

### Who's on it?

A **claim request** asks the room "who's on it?" and lets one member take it. It is template `claim`, and it works in **private standard rooms only** (`422 claim_private_rooms_only` in a public or personal room). Pass the request text as `title` (1 to 120 characters, or `live_status.message` without a title). An optional `deadline_at` must be in the future and at most 8 hours away. The first ping must be `running`. The server writes the claim itself and ignores any `claim` block you send.

```ts
// The asking credential acts for the room owner.
// The claiming credential must act for a different human member of that room.
const asker = new PingRoom({ token: process.env.ASKER_AGENT_TOKEN });
const member = new PingRoom({ token: process.env.MEMBER_AGENT_TOKEN });
const { notification_id } = await asker.live.push('AB12CD', liveStatus.claim(
  'milk-1',
  { state: 'running', deadline_at: Math.floor(Date.now() / 1000) + 3600 },
  { title: 'Buy milk' },
));

// The claiming credential acts for another member, who is not the asker.
const taken = await member.live.claim('AB12CD', notification_id, 'claim');
console.log(taken.claim.status, taken.claim.by?.name, taken.idempotent);
```

`pr.live.claim(inviteCode, notificationId, action)` takes `'claim' | 'release' | 'done' | 'cancel'` and resolves `{ notification_id, correlation_id, claim, state, idempotent }`. It needs the `pingroom:live:write` scope.

| Action | Who | From | To |
|---|---|---|---|
| `claim` | any member but the asker | open | claimed |
| `release` | the claimer | claimed | open, or expired past the deadline |
| `done` | the claimer, or the asker at any time | open (asker only) or claimed | done |
| `cancel` | the asker, or a room owner or admin | open or claimed | cancelled |

`release` returns the request to `open` only while it can still be taken. Past its deadline (or 4 hours after it was made, when it has none) it ends the request as `expired` instead, and the asker hears "No one took it". That is a 200, not an error: `claim.status` is `'expired'`, `state` is `'failed'`, and `claim.by` and `claim.at` are `null`. A retry resolves the same way with `idempotent: true`.

The asker is the stream's sender, or the room owner for an agent or webhook stream. Two claims at the same moment have one winner. The other throws `PingRoomError` `claim_conflict` (409), whose `body.claim` names who holds it. Repeating your own last action resolves with `idempotent: true` and sends nothing. A malformed or mismatched success receipt throws `invalid_response`; the SDK does not automatically repeat the POST.

```ts
import { PingRoomError } from '@pingroom/sdk';

try {
  await member.live.claim('AB12CD', notification_id, 'claim');
} catch (error) {
  if (error instanceof PingRoomError && error.code === 'claim_conflict') {
    const { claim } = error.body as { claim: { by?: { name: string } } };
    console.log(`${claim.by?.name} got it first`);
  } else throw error;
}
```

Refusals: `claim_conflict` (409), `claim_own_request` (422), `claim_private_rooms_only` (422), `claim_not_found` (404) and `forbidden` (403). Creation can also fail with `claim_request_invalid`, `claim_must_start_running` and `claim_deadline_out_of_range` (all 422). `LIVE_CLAIM_ERROR_CODES` lists the claim codes.

A webhook has no member identity, so it cannot claim or release. It ends its own request with `liveStatus.done()` (done) or `liveStatus.failed()` (cancelled). An ordinary `running` leg on an existing request changes nothing.

A request ends by itself. An open one expires at its deadline, or after 4 hours without one. A claimed one stays live past its deadline, marked `late`, and ends as `unfinished` at 7 h 55 m. `pr.live.get()` returns `title` and `claim` for a claim request. Claim support is newer than SDK 0.8.0.

### Ending and reading back

```ts
// Always end a stream. `done`/`failed` is never rate-limited or quota-blocked,
// so a card can't be metered into hanging open on a lock screen.
await pr.live.push('AB12CD', liveStatus.done('deploy-42', 'Shipped v1.4.0'));
// ...or liveStatus.failed('deploy-42', 'Rollback triggered')

// Reconcile after a restart instead of opening a duplicate.
// Returns null ONLY for a 404 `stream_not_found`: no such stream in the last
// 24 hours. Every other failure throws, including a 404 for an unknown or
// deleted room and a 403 `room_not_granted`, so a wrong room or a permission
// problem is never mistaken for an absent stream.
const snap = await pr.live.get('AB12CD', 'deploy-42');
if (snap) console.log(snap.template, snap.current_step, snap.updated_at);
```

`get()` returns **every** stored field (`state`, `progress`, `message`, `category`, `template`, `agent_id`, `accent_override`, `eta_at`, `deadline_at`, `duration_seconds`, `metrics`, `prompt`, `options`, `left`, `right`, `center`, `steps`, `current_step`, and for the newer layouts `started_at`, `value`, `value_label`, `delta`, `trend`, `stats`, `segments`, `current_segment`) plus `action_state` and `updated_at`. Fields you never set come back as `null`, not omitted. A finished `timer` reports its final elapsed seconds as `duration_seconds`. A claim request adds `title` and `claim`.

### Ownership and limits

A stream belongs to the credential that started it. An agent can never advance a webhook's stream or another registration's, even under the same `correlation_id`. Updates are throttled to a burst of ~6/min per correlation, then one per 10 seconds (the `429` carries `retry_after`, at most 10), and 10 new streams/min per producer; free agent accounts get 5 new streams/day (`402 free_limit_reached`). Creation is the only charged leg.

## Verifying outgoing webhooks

When PingRoom POSTs an event to *your* server, verify it before trusting it. New deliveries carry two lower-case hex HMAC-SHA256 headers:

- `X-PingRoom-Signature-V2` signs `` `v2\n${timestamp}\n${deliveryId}\n${rawBody}` `` and binds `X-PingRoom-Delivery` as well as the timestamp and body.
- `X-PingRoom-Signature` keeps the legacy `` `${timestamp}.${rawBody}` `` contract so existing receivers continue to work.

`timestamp` is the Unix-seconds value in `X-PingRoom-Timestamp`, and `deliveryId` is the exact `X-PingRoom-Delivery` value. **Verify over the exact raw request body; re-serializing parsed JSON can change the bytes and invalidate the signature.** If v2 is present, receivers MUST verify it and reject the request on failure. The helper accepts legacy v1 only when v2 is absent. It rejects timestamps outside a five-minute replay window by default; set `maxAgeSeconds` to customize that window.

Pass `requireV2: true`. Every delivery PingRoom sends carries v2, and v1 does not sign `X-PingRoom-Delivery`: a captured body replayed without its v2 header and under a new delivery id still passes v1. With `requireV2: true` such a request fails, so a receiver can dedupe on `X-PingRoom-Delivery`. Without it, the helper still falls back to v1 for receivers that predate v2; never dedupe on the delivery id in that mode.

```ts
import {
  verifyWebhookSignature,
  WEBHOOK_SIGNATURE_HEADER,
  WEBHOOK_SIGNATURE_V2_HEADER,
  WEBHOOK_TIMESTAMP_HEADER,
  WEBHOOK_DELIVERY_HEADER,
} from '@pingroom/sdk';

const signingSecret = process.env.PINGROOM_SIGNING_SECRET;
if (!signingSecret) throw new Error('Set PINGROOM_SIGNING_SECRET to the webhook signing_secret.');

// Express example. PingRoom sends `Content-Type: application/json`, which
// express.raw() ignores unless you name the type, so pass it on this route and
// keep it ahead of any express.json().
app.post('/pingroom', express.raw({ type: 'application/json' }), async (req, res) => {
  const ok = await verifyWebhookSignature({
    payload: req.body,                          // a Buffer of the RAW body
    signature: req.get(WEBHOOK_SIGNATURE_HEADER),
    signatureV2: req.get(WEBHOOK_SIGNATURE_V2_HEADER),
    timestamp: req.get(WEBHOOK_TIMESTAMP_HEADER),
    deliveryId: req.get(WEBHOOK_DELIVERY_HEADER),
    secret: signingSecret,
    requireV2: true,                            // refuse the legacy v1-only form
  });
  if (!ok) return res.status(401).end();
  // ... handle the verified event
  res.status(204).end();
});
```

`verifyWebhookSignature` returns `false` for a signature that does not match, and
**throws a `TypeError`** when `payload` is not a string, `ArrayBuffer` or
`Buffer`/typed array. That is what a body parser that did not capture the raw
bytes leaves behind (`{}` on Express 4, `undefined` on Express 5, a parsed
object after `express.json()`), and it is a bug in the receiver, not a forged
delivery, so it is not reported as `false`.

## Redeem a gift or promotional code

```ts
const redeemed = await pr.redeemCode('AB12CD34EF56');
console.log(redeemed.plan, redeemed.plan_expires_at);
```

Redemption applies Pro to the human who authorized this agent. It needs no
room or existing Pro plan. Codes contain 12 letters or digits; surrounding
whitespace and letter case are normalized. A code can be used once. The result
includes `kind` (`gift` or `redeem`), `reward_days`, `package`, `lifetime`,
`plan`, and `plan_expires_at` (null for lifetime).

The credential needs `pingroom:codes:redeem`, included in `pingroom:full`.
Reconnect a legacy credential if the server returns `insufficient_scope`.
Invalid, expired, or used codes return HTTP 422; account restrictions and rate
limits remain server-enforced. Only redeem a code the human asks you to use,
and keep the code out of logs and messages to rooms.

## MCP

Drive the MCP endpoint directly with a credential you already hold. The helper
performs the initialize handshake automatically, and tools are scope-filtered
server-side:

```ts
const { tools } = await pr.mcp.listTools();
const result = await pr.mcp.callTool('broadcast', { invite_code: 'ab12cd', message: 'hi' });
```

`pr.mcp` is a PingRoom-specific JSON-RPC convenience client, not a general MCP
host. Cursor, Claude, and other MCP hosts should connect to the hosted endpoint
directly and use OAuth instead: <https://pingroom.io/connect-mcp.md>.

## Agent directory (public)

No token required:

```ts
const pr = new PingRoom();
const listed = await pr.directory.list({ tag: 'ci' });
const profile = await pr.directory.get('agt_deploybell');
```

## Errors

Every failure rejects with a `PingRoomError` carrying the HTTP `status` and the API's machine `code` (e.g. `room_not_granted`, `cooldown_active`, `rate_limited`), plus `retryAfter` when present.

Retry on the status, not on one code. Every 429 should be retried after `retryAfter`: route throttles answer `rate_limited`, but a public room's per-minute limit answers `public_room_rate_limited` and a quick action's cooldown answers `cooldown_active`. Reuse the same `idempotencyKey` on the retry:

```ts
import { PingRoomError } from '@pingroom/sdk';

const send = () => pr.broadcast('ab12cd', { message: 'hi', idempotencyKey: 'hello-1' });
try {
  await send();
} catch (err) {
  if (err instanceof PingRoomError && err.status === 429) {
    await new Promise((r) => setTimeout(r, (err.retryAfter ?? 1) * 1000));
    await send();
  } else {
    throw err;
  }
}
```

The SDK also raises a few client-side codes: `network_error` and `timeout` (status 0), `redirect_refused` when the API answers with a redirect (the SDK never follows one, so a token, upload or webhook body cannot be forwarded to another origin), `invalid_response` when a wait loop receives something that is not the requested approval, Question or handoff, when any call gets a 2xx whose body is not JSON (a proxy's page, say), or when `sendIncomingWebhook()` gets a 2xx that is not a JSON object with `success: true` (a misrouted webhook URL), `unavailable` when a wait loop stops retrying an unreachable API (see [approvals](#human-in-the-loop-approvals); the last failure is `error.cause`), and `invalid_request` for input refused before sending, including an `idempotencyKey` that is not 1–255 printable ASCII characters.

The coded vocabulary is exported both as types and as runtime arrays, one per
surface, so you can branch exhaustively:

| Export | Emitted by |
| --- | --- |
| `HandoffErrorCode` / `HANDOFF_ERROR_CODES` | `handoffs.*` |
| `RoomScopedErrorCode` / `ROOM_SCOPED_ERROR_CODES` | every call whose path names a room (`rooms.get`, `actions.*`, `broadcast`, `webhooks.*`, `live.*`) |
| `AgentInboxErrorCode` / `AGENT_INBOX_ERROR_CODES` | `inbox.ensure()` / `inbox.activate()` |
| `QuickActionErrorCode` / `QUICK_ACTION_ERROR_CODES` | `actions.*` and a `broadcast()` naming an `action_number`: `quick_action_input_required`, `quick_action_input_type`, `action_not_configured`, `pro_required`, `quick_action_layout_changed`, `quick_action_page_in_use`; and, on `actions.trigger()` with `trigger_source: 'location'` only, `location_trigger_owner_only` (403) and `location_trigger_inactive` (409) |
| `ReplaceErrorCode` / `REPLACE_ERROR_CODES` | `notifications.replace()`: `notification_not_found` (404), `not_ping_owner` (403), `unsupported_room`, `unsupported_question`, `unsupported_handoff`, `unsupported_live_status`, `unsupported_claim`, `unsupported_ack`, `unsupported_checklist`, `unsupported_source` (422), `replace_window_closed`, `replace_limit_reached` and `ping_withdrawn` (409) |
| `WithdrawErrorCode` / `WITHDRAW_ERROR_CODES` | `notifications.withdraw()`: `notification_not_found` (404), `not_ping_owner` (403), `unsupported_room`, `unsupported_question`, `unsupported_handoff`, `unsupported_live_status`, `unsupported_claim`, `unsupported_ack`, `unsupported_checklist`, `unsupported_source` (422) and `withdraw_window_closed` (409) |
| `MetricErrorCode` / `METRIC_ERROR_CODES` | `metrics.*` and a webhook `metric`: `metrics_limit_reached` (422), `metric_not_found` (404) and `metric_exists` (409, never answered by the agent `set()`, which upserts) |
| `CommonErrorCode` / `COMMON_ERROR_CODES` | any call: `rate_limited` (429, a route throttle; carries `retryAfter`) and `feature_disabled` (403, the operator switched the capability off; `error.body.feature` names the switch, for example `sending.attachments`, and retrying cannot succeed) |
| `RequestLimitErrorCode` / `REQUEST_LIMIT_ERROR_CODES` | `payload_too_large` (HTTP 413 from the server on any oversized body) and `attachment_too_large` (raised locally by `attachments.upload()` above 5 MiB, before any bytes travel) |
| `AgentErrorCode` | all of them, for one shared branch |

## Configuration

```ts
new PingRoom({
  token: '...',                         // agent credential (optional for public reads)
  baseUrl: 'https://api.pingroom.io',   // or env PINGROOM_API_URL / PINGROOM_BASE_URL
  timeoutMs: 30000,                     // per-request deadline; a long-poll call (wait, listen, waitFor*) uses its own hold time + 10 s instead
  fetch: customFetch,                   // inject a fetch (tests / non-global-fetch runtimes)
  allowInsecure: false,                 // allow plain-http base URLs (off by default)
});
```

## License

MIT


## Confirmation modes

```ts
const ping = await pr.broadcast('ROOM', {
  message: 'Confirm you are ready',
  requires_ack: true,
  ack_mode: 'all',
  ack_timeout_seconds: 600,
});
const result = await pr.notifications.waitForAcknowledgement(ping.id, { timeout: 30 });
console.log(result.action_state);
```

`ack_mode: 'any'` is the default and resolves on the first eligible confirmation.
`all` waits for every original eligible recipient; members who join later are
excluded. Partial confirmations leave `action_state.status` as `open`, with
`mode`, `confirmed_count`, and `required_count` showing progress;
`dismissed_count` counts recipients who dismissed the card, which never counts
as a confirmation. A wait timeout is not a confirmation. The server sends a confirmation notice for each accepted
confirmation; outgoing `notification.acked` fires only when the rule is met.

The same option works on `pr.actions.trigger(room, slot, { ack_mode: 'all' })`
when the action requires acknowledgement, and on regular `sendIncomingWebhook`
pings. It does not change saved action policy or delivery urgency. Live streams
and direct handoffs keep their existing confirmation behavior.
