# Webhooks: signal-only by design

A note on Pryv's webhook semantics, recorded during the
implementer-perspective gap-probing session (Q7, 2026-05-19) because
the design choice is non-obvious + has substantive security
implications worth surfacing.

## The design

Pryv's `webhooks.*` API methods let an access subscribe to a
notification URL. When something changes for the subscribing
access, new event, modified stream, access mutation, etc., Pryv
POSTs a small notification to the URL.

**The notification body does not contain the changed data.** It
contains the equivalent of a signal: "something changed for the
access you subscribed for; come fetch via authenticated GET if you
want the new state".

To consume the change, the receiver makes an authenticated GET
back to Pryv using the access token it already holds, exercising
the same `events.get` / `streams.get` paths a polling client would
use.

## Why this design

The implementer would expect, based on Stripe / GitHub / Slack
webhook conventions, that Pryv would POST the event payload to
the receiver, with HMAC-SHA256 signing + delivery id + replay-
window timestamping to make the push surface tamper-resistant
and replay-resistant.

Pryv took the opposite design choice: keep the data behind the
authenticated GET, use webhooks only as a wake-up signal. This
sidesteps almost all of the security questions that wrap classic
push-with-content webhooks:

| Concern with push-with-content | Pryv signal-only consequence |
|---|---|
| HMAC signing of body so receiver can authenticate the sender | Not required for data protection: no sensitive content in the body to authenticate. Forged signal → at worst an extra authenticated GET that returns the same data. Available all the same from open-pryv.io 2.0.0-rc.90: a per-webhook secret and a `Pryv-Signature` header (see "Signed calls" below). |
| Per-delivery nonce + replay window | Not required for data integrity: replayed signal → idempotent GET. Receiver de-dupes by event state. The signature carries a timestamp, so a receiver can refuse a call outside a 300 s window; no nonce. |
| Token leakage in webhook body | Impossible by construction: tokens stay with the receiver, not in the wire payload. |
| Body-content tampering by attacker proxy | No sensitive content to tamper with. |
| Receiver-side body validation logic complexity | Eliminated: receiver code path is the same authenticated GET it uses for everything else. |

The authentication surface stays on the **read path** (the one
already secured by access + permissions + audit), instead of being
duplicated on a new **push path** (where it's a known to be
implemented wrong in the wild).

## What still matters operationally

The signal-only design does not eliminate every webhook concern.
The following still apply:

- **TLS on delivery.** Pryv should POST only to HTTPS URLs (or
  explicitly opt-out for local dev). Leaking the *existence* of a
  change can be a low-grade information leak (an oracle for change
  detection on a private account).
- **Delivery retries + back-off.** Best-effort delivery is fine
  for a wake-up signal, but the receiver should know when delivery
  is consistently failing so it can switch to polling fallback.
  Pryv's webhook lifecycle includes failure counters + a state
  flag the receiver / operator can monitor.
- **Receiver poison-pill protection.** A malicious receiver could
  return slow / hanging responses to consume Pryv worker
  resources. Standard fetch timeouts + per-receiver concurrency
  caps mitigate. This is an operator concern; Pryv-side defaults
  should be sane.
- **GET-side authentication.** The receiver's GET back to Pryv
  uses the access token + permission chain, the same path used
  for any other read. All the GDPR Art.15 / §164.524 / §1798.100
  protections apply.

## Scoped delivery: narrows the signal even further (2026-06)

Webhooks (and socket.io real-time notifications) can now be filtered to
**named scopes**: each an `events.get`-shaped query of one resource kind
(`events` / `streams` / `accesses`). This strengthens the signal-only posture
on two compliance-relevant axes:

- **Still signal-only, even thinner.** The delivery carries only the **matched
  scope key names** the subscriber itself chose (e.g. `"chat"`, `"diary"`), no
  ids, no content, not even which stream changed. A webhook learns "the slice you
  named X changed", nothing more. The receiver still fetches via the authenticated
  GET path. So every row above holds; the wire payload is now subscriber-opaque
  names rather than a coarse marker.
- **The change-detection oracle is bounded by permissions.** The one residual
  concern under "What still matters", that the *existence* of a signal leaks
  change-detection on a private account, is narrowed: a scope is bound at
  registration to what the subscribing token can read (the same permission +
  recursive stream-expansion `events.get` performs), and an unreadable stream is
  rejected. A scope can therefore never fire for data the token couldn't already
  read. On access **narrowing**, out-of-permission scopes are pruned; on access
  **revocation**, socket connections are dropped. So the oracle never exceeds the
  token's existing read scope.
- **Internal streams out of reach (open-pryv.io 2.0.0-rc.100, master
  `343208a0`, `60dbfd12`, `ad226bbf`).** Until
  then a scope could name the internal streams of cross-account messaging or
  account delegation (`:_cmc:_internal…`, `:_delegation:_internal…`), which
  `events.get` strips from every query: with its content conditions, the scope's
  match told about records the token can never read. From that release such a
  scope is refused `400 invalid-parameters-format` (a bare id, `streamId`, `any`
  or `all`, with or without the do-not-expand marker `!`), at `webhooks.create`,
  `webhooks.update` and a socket's `subscribe`; a stored webhook scope on one is
  dropped at the webhook's next rescope `[WHSI1]`, `[WHSI2]`. The same release
  answers an invalid `content` / `clientData` condition `400` as `events.get`
  does (it answered `500`) `[WHRF1]`..`[WHRF3]`, and a rescope that fails for a
  reason other than a refusal keeps the stored scopes instead of dropping them
  for good `[WHRP1]`..`[WHRP3]`. From open-pryv.io 2.0.0-rc.110 the notification engine
  also drops any scoped signal naming such a stream, whatever the scope was
  prepared with `[HDNF]`: a scoped subscription is never told of a change in
  these streams.
- **Access scopes follow their accesses (open-pryv.io 2.0.0-rc.101).** An
  `accesses` scope (open to a personal
  access only, which reads every access of the account anyway) that lists
  `accessIds` was told of a listed access's deletion but never of its updates,
  since an update gives the access a new versioned id; a listed id now matches
  every version of that access, with or without its serial `[SNAC4]`,
  `[SNED10]`. On socket.io such a scope also lost its filter when the scopes
  were resolved again (every 30 s by default, or after a stream or access
  change), then waking the subscriber for the changes of other accesses: more
  signals than it declared, never more than its token could read. Scopes are
  now resolved again as they were at subscription `[SNAC3]`.
- **Events the core writes itself (open-pryv.io 2.0.0-rc.104, commits `19aae72e`,
  `c52fe143` on master).** Scoped delivery followed API writes
  only: the events Pryv writes or stamps outside an API call reached scoped
  subscribers never, and unscoped ones as a coarse `eventsChanged` or not at
  all. The visible case: the accept copy of cross-account messaging written
  into the requester's `:_cmc:inbox` notified nobody, so a scoped consumer of
  the inbox missed accepts. From that release these writes (the inbox copy,
  trigger status stamps, invites marked accepted or revoked, relationship
  records, revoke arrivals, the local record of a scope update, a group's
  member-sweep record) go through the same scoped path as an API write: the
  payload is built from the stored row read back by id (shared-secret items
  redacted as for a read), matched against each subscriber's scopes bound to
  its access, and the delivery still carries the matched scope keys only. A
  scope that does not cover the stream, or whose access cannot read it, is not
  told `[CISN1]` (socket.io), `[CISN2]` (webhook), `[HIAN1]`, `[HIAN2]`,
  `[AUHN1]`, `[GA22]`, `[ECNT1]`..`[ECNT6]`. Nothing here widens the read
  bound above; unscoped listeners may get more `eventsChanged` than before,
  and a trigger is notified once per status stamp (two or three signals per
  request).
- **More of the core's own writes; stream deletions and updates leaving a
  scope (open-pryv.io 2.0.0-rc.106).** The same scoped path now also carries
  the account fields `account.update` writes and the entries of the emails
  container, the `duration` of a high-frequency series event the server
  extends, shared-secret items (created, consumed or discarded by a
  retrieval, scrubbed at expiry; never covered by a `*` scope, and only the
  personal token and the creating access can scope on an access's items),
  `events.deleteAttachment`, the developer-space records and more
  cross-account messaging stamps `[CWSN1]`..`[CWSN11]`, `[HFSN1]`,
  `[HFSN2]`, `[HSNT1]`, `[CSAN1]`, `[HMAN1]`, `[HMAN2]`, `[SSXS3]`. The
  final `streams.delete` tells each scope of the events it moves, detaches
  or deletes (above 100 events, one signal per covering scope, matched at
  stream level), and `events.update` now also tells a scope the event
  leaves. A signal still carries no event and never more than the scope's
  access can read; the payload of a shared secret is never part of one.
  Unscoped listeners may get more `eventsChanged`, a signal that some event
  of the account changed and nothing else.

This is a **data-minimisation** improvement (the receiver is woken only for the
slices it declared, bounded by its grant) on top of the existing transmission-
surface narrowing.

## Signed calls (open-pryv.io 2.0.0-rc.90)

Signal-only keeps data off the push path; it does not tell your receiver that
a call really comes from your platform. Before this release the only way was a
secret placed in the webhook URL. From open-pryv.io 2.0.0-rc.90 each webhook can carry its own signing secret:

- **The secret.** `webhooks.create` returns `secret` (`whsec_` followed by 32
  random bytes in base64url) in its result, once; no other method returns it
  `[WHSG5]`, `[WHSG8]`. It is stored in clear with the webhook in the account's
  database (as access tokens are up to 2.0.0-rc.91; from 2.0.0-rc.92,
  access tokens are stored as a keyed hash plus an encrypted copy, the webhook
  secret is not; from open-pryv.io 2.0.0-rc.94 it is stored sealed, bound to the account, and a webhook whose
  secret does not open reads `inactive`, unsigned, and makes no call until the
  secret is rotated), and travels with a server backup (in clear), so a
  restore keeps signing with the same value `[WHSR5]`; a deleted webhook keeps
  no secret `[WHSR4]`. It never enters the messages the API processes exchange
  to start or reload a webhook `[WHSG7]`, `[WHSM1]`.
- **The header.** Every call of a webhook with a secret carries
  `Pryv-Signature: t=<unix seconds>,v1=<hex>`, the HMAC-SHA256 under the secret
  of `t`, a `.` and the exact bytes of the body `[WHSG1]`, `[WHSG2]`, `[WHSG9]`.
  Retries and `webhooks.test` are signed afresh with a new time `[WHSG3]`,
  `[WHSG4]`. Your receiver verifies on the raw body with a constant-time
  comparison and refuses a `t` more than 300 s from its clock. There is no
  delivery id or nonce: a replay inside the window costs one extra
  authenticated GET, as above.
- **Rotation.** `webhooks.rotateSecret` (`POST /{username}/webhooks/{id}/rotate-secret`)
  replaces the secret at once and returns the new one; the running webhook
  reloads and signs with the new secret only `[WHSR1]`, `[WHSR7]`, `[WHSP1]`,
  `[WHST1]`. It follows the access rules of `webhooks.update`: another app's
  access is refused, and so is an account delegate for a webhook whose URL it
  may not read in full; the account owner may rotate an app's secret, which
  the app then no longer knows `[WHSR2]`, `[WHSR3]`. A call already under way
  may still carry the previous signature. From open-pryv.io 2.0.0-rc.100
  (master `5908be7f`) a delegate's personal
  access may update, delete or test only the webhooks it created (those of the
  accesses it created), as for the rotation: it can no longer point the
  owner's webhooks at another receiver `[ADCR12]`, `[DPRN3]`.
- **Existing webhooks.** Webhooks created before this release have no secret
  and send unsigned calls (`signed: false` on the webhook) until
  `webhooks.rotateSecret` gives them one `[WHSG6]`, `[WHSR6]`. If your
  receivers rely on the signature, rotate each legacy webhook once and refuse
  unsigned calls on your side.

## Matrix rows that benefit from this framing

| Scope | Row | Why this matters |
|---|---|---|
| gdpr | Art.5(1)(c) data minimisation | scoped delivery wakes the receiver only for the slices it declared interest in, bounded by its token's read scope; payload is subscriber-chosen key names only |
| gdpr | Art.32 security of processing | webhooks are part of the transmission surface; signal-only design narrows the attack surface; signed calls let the receiver authenticate the sender |
| hipaa-security | 164.312(e)(1) transmission security | TLS-only delivery + no PHI in webhook body + signed calls |
| hipaa-security | 164.312(e)(2)(i) integrity controls | webhook bodies carry no PHI to require integrity |
| hipaa-security | 164.312(e)(2)(ii) encryption | webhook bodies carry no ePHI; encryption requirement narrowed |
| iso-27001 | A.8.20 networks security | signal-only narrows the cross-network data surface |
| iso-27001 | A.8.21 network services security | same |
| iso-27001 | A.8.24 use of cryptography | the per-webhook signing secret belongs in the key inventory |
| soc2 | CC6.6 boundary protection | a signed call lets the receiver refuse calls from outside the platform |
| pipeda | Principle.4.7 safeguards | transmission-surface narrowing for the multi-aspect safeguards row |

These rows should reference this note when an implementer is
likely to ask the webhook-security question explicitly.

## Sample reasoning for an implementer evaluating Pryv

If your receiver application logs everything it gets posted to it
(common in dev / observability setups), the worst case under
signal-only webhooks is **logging the fact that a change happened**
plus the access id that subscribed. No PHI / PII goes through the
log path; no tokens go through the log path. Logging hygiene
expectations on the receiver shrink accordingly.

Under push-with-content webhooks the receiver's log would have
captured the full event payload, a real data-leak surface that
needs the receiver to discriminate "log this header / don't log
this body" carefully.

## Related primitives

- `webhooks`: see `docs/pryv-primitives.md`.
- `access`: the GET path the receiver uses to fetch the changed
  data.
- `permissions`: scope the receiver's GET to only what the access
  token allows.
- `audit`: both the signal-send + the receiver's GET show up in
  the audit log (the latter under the receiver's access id).
