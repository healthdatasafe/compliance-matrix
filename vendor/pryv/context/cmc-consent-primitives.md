# CMC + `consent/*` event types: what the primary consent record is

Source-of-truth for matrix claims about how Pryv carries consent across
accounts. Findings from reading `open-pryv.io/components/cmc/` and
`data-types/src/consent.json` directly.

## Release status (verified)

- `open-pryv.io`: CMC merged to master, shipped as **plugin** in 2.0.0-pre.3
  (`components/cmc/`). The plugin is the manifest-level on/off toggle (loaded
  or not).
- `data-types`: `consent/*` formats merged to master (`c76fc07`). Built
  artefacts at `https://raw.github.com/pryv/data-types/master/dist/{event-types,flat,flat.min}.json`.
- Client SDK: `@pryv/cmc` npm package (sibling to `@pryv/monitor`,
  `@pryv/socket.io`).

## The architecture in one sentence

**The access (with its versioned `permissions` + `clientData`) is the primary
durable consent record. The `consent/*` events are the wire-shape of the
state transitions that establish, modify, or tear down that record.**

## What `consent/*` formats are

Eleven formats on the cross-account consent state machine (event-type
catalogue 1.5.0, bundled with open-pryv.io 2.0.0-rc.97; the first ten
since catalogue 1.3.0, bundled with open-pryv.io 2.0.0-rc.53):

| Format | State transition | Who writes it |
|---|---|---|
| `consent/request-cmc` | Issue a request | Requester app (carries title/description/consent text + requested permissions + features + expiry) |
| `consent/accept-cmc` | Accept a request | Accepter app (local trigger) → Accepter plugin (peer-delivered) |
| `consent/refuse-cmc` | Refuse a request | Accepter app |
| `consent/back-channel-cmc` | Post-acceptance handshake | Requester plugin |
| `consent/revoke-cmc` | Tear down established consent | Either party's app |
| `consent/scope-request-cmc` | Propose scope change | Collector app |
| `consent/scope-update-cmc` | Apply scope change | User-side app or plugin |
| `consent/invalidate-link-cmc` | Invalidate an open-link capability, or (since 2.0.0-rc.56) a single-use invite nobody accepted yet | Requester app (on the invite's own scope or an ancestor, since 2.0.0-rc.53) |
| `consent/member-access-cmc` | A group member asks the group's core for an access of their own on a patient's account | Member app, through its membership access (group accounts, 2.0.0-rc.53) |
| `consent/member-revoke-cmc` | Record of the sweep that deletes a departing member's accesses | Group's plugin only; a client write is refused (group accounts, 2.0.0-rc.53) |
| `consent/relationship-cmc` | Record of each accepted relationship, ended on teardown, revived by a new accept | The CMC plugin only; a client create is refused (2.0.0-rc.97) |

From open-pryv.io 2.0.0-rc.97 (catalogue 1.5.0) the eleventh format,
`consent/relationship-cmc`, is the requester core's record of each
accepted relationship (see "The relationship record" below), and
`message/chat-cmc` gains the server-set `from` and `sentBy` fields.

These are **typed events validated server-side by the CMC plugin**.
Group accounts (open-pryv.io 2.0.0-rc.53) also add a
`request.membership` flag on `consent/request-cmc`. See "Group
accounts" below.

## Where the consent text actually lives

`consent/request-cmc` `.request` field:

```yaml
request:
  title:        { en: "...", fr: "..." }    # localized text
  description:  { en: "...", fr: "..." }    # localized text
  consent:      { en: "...", fr: "..." }    # THE consent assertion shown to user
  permissions:  [{streamId, level}, ...]    # what's being granted
  features:     { chat, systemMessaging }   # each true unless set to false
  expiresAt:    <unix-seconds>
```

This event lives on the requester's own account. It records what was
*asked*. Pryv does not lock it: if the requester's app updates it, the
previous version is kept only on a deployment with
`versioning.forceKeepHistory: true` (off by default, see
`event-history.md`), so treat a sent request as write-once. The copy a
capability serves to accepters is server-stamped into the capability's
internal offer stream (`components/cmc/README.md`). Open-link invites may carry
`expiresAt: null` (no expiry); the link is then ended by
`consent/invalidate-link-cmc`, and the consent record of each participant is
unaffected by the link's lifetime.

Since open-pryv.io 2.0.0-rc.56 (https://github.com/pryv/open-pryv.io/issues/160)
the same event also withdraws a **single-use** invite nobody accepted yet: the
capability flips to `invalidated`, the `consent/request-cmc` trigger's
`content.status` becomes `invalidated` (with `invalidatedAt`, `reason`), and a
later accept fails with `cmc-capability-invalidated` `[CN100]`, `[IS13]`,
`[CMCIL-C]`. A withdrawal that races an accept wins: the accept is refused and
no relationship is left `[CN102]`. On an accepted single-use invite it stays a
no-op success `[CN101]`, `[CMCIL-C2]`; withdrawing an invite is not withdrawing
a consent already given (that is `consent/revoke-cmc`). The offer text stays
readable through a withdrawn link until it expires `[CN103]`, so give
sensitive invites a short `expiresAt`. Earlier releases accepted the event on a
single-use invite as a no-op, so a link sent to the wrong person stayed usable
until it expired.

On `accept-cmc`, the plugin transactionally:
1. Creates the bidirectional shared access pair (one access on each side).
2. Each access's `permissions` enforce the granted scope (technical control).
3. The access's `clientData` carries metadata about the relationship
   (counterparty identity, app code, originating request ref).

The access pair is the **durable contract**. The events are the **messages
that established it**.

## Relationship features: which channels the consent covers

Since open-pryv.io 2.0.0-rc.38 (merge `7aab1e85`, tag commit `37819f45`,
https://github.com/pryv/open-pryv.io/issues/149; code
`components/cmc/src/features.ts`, `handleAccept.ts`,
`handleIncomingAccept.ts`) a relationship's `features` (`chat`,
`systemMessaging`) are part of what the consent records and enforces, not a
client-side hint:

- **Your offer sets the ceiling; Pryv resolves it.** Each feature is granted unless
  the offer's `content.request.features` sets it to `false`; the accept's
  `content.features` may only narrow that (a `false` turns a feature off, a
  `true` against an offer that turned it off is ignored, no error)
  `[FE01]`..`[FE06]`, `[HA43]`, `[HA44]`, `[HA45]`. Each side resolves
  against its own copy of the offer, so a delivered accept claiming more than
  the requester offered is cut back on the requester's side `[IA18]`,
  `[IA19]`, `[IA21]`; an accept that does not arrive through the capability
  (posted on the inbox with a back-channel token) can only narrow the
  relationship the requester already holds, never widen it `[IA22]`,
  `[IA23]`, `[CN68]`. If the requester's copy of the offer cannot be read,
  the delivered value is used, which can still only narrow, and a warning is
  logged `[IA20]`. Malformed `features` on an accept are refused (`400`,
  `cmc-invalid-event-content`) `[VA04]`, `[VA05]`.
- **Recorded on both sides.** The resolved pair is stamped on the person's
  `consent/accept-cmc` trigger when it completes, on both relationship
  accesses (`clientData.cmc.features`) and on the requester's inbox mirror
  `[CD28]`, `[IA02F]`, `[HA01G]`; an `events.update` of the accept keeps the
  stored value `[APB16]`. Before rc.38 the value was taken from the accept as
  written, so an accept without `features` recorded `null` and an accepter
  could record chat against an offer that excluded it.
- **No channel the consent did not cover.** With `chat` resolved false,
  neither side gets a per-peer chat stream (`<scope>:chats:<peer>`) nor a chat
  permission on the relationship access; the `<scope>:chats` parent and the
  collectors stream still exist `[CN62]`, `[CN63]`, `[AN05]`, and an app
  writing a chat there gets `unknown-referenced-resource` `[CN66]`. Alerts
  still travel when `systemMessaging` is on `[CN64]`.
- **Inbound guard.** A counterparty writing `message/chat-cmc` directly with
  its relationship token (create, edit, or retyping another event to it) is
  refused with `403 forbidden`, `error.data.id: 'cmc-chat-disabled'`, when the
  relationship's `features.chat` is false; likewise `notification/alert-cmc`
  / `notification/ack-cmc` with `systemMessaging: false`
  (`cmc-system-messaging-disabled`). Scope requests and scope updates are
  never gated `[CH07]`..`[CH11]`, `[CN65]`.
- **Relationships accepted before rc.38 are not re-provisioned.** They keep
  their chat stream and chat permission; the inbound guard still refuses a
  counterparty's chat write when their recorded `features.chat` is false, and
  a relationship recording no features at all stays permissive `[CH09]`. An
  app deciding whether to offer chat must read `features` (on the accept
  event, or `listAcceptedRelationships` in `@pryv/cmc`), not the existence of
  the chat stream.

What this gives the implementer: the communication channels between the two
parties are bounded by what the person accepted, and recorded where the
consent is recorded. Whether to offer chat or system messaging in a given
offer (and what your consent text says about it) stays your decision.

### The `reach` term (relationship reach)

From open-pryv.io 2.0.0-rc.111 (code `components/cmc/src/features.ts`, `reachRoster.ts`,
`handleReachAccess.ts`, `reachStamp.ts`, `reachSweep.ts`; public description
in open-pryv.io `components/cmc/README.md`, "Relationship reach") a third
feature joins `chat` and `systemMessaging`, with the opposite default:

- **Both sides must say yes.** `reach` is true only when the offer
  (`request.features.reach`) and the accept (`features.reach`) both say
  `true`, on a delegable offer (`accessType: 'app'`); absent on either side
  it is false, and a membership never has it `[RCH1]`, `[RCH3]`, `[RCH3B]`,
  `[RCH3C]`. The resolved value is stamped where the other features are, and
  on the relationship record.
- **What it lets the requester do.** An application the requesting account
  authorized, holding the feature permission `relationshipReach: allowed`
  (never held by default) and an anchor on the relationship's scope stream,
  lists the relationships under ids that carry no identity
  (`cmc.reachRoster`) and obtains a read-only access on the person's account,
  within the grant as it stands (read live), for two hours at most
  (`cmc.reachAccess`) `[RRO1]`, `[RRO5]`, `[RAS1]`, `[RAS3]`. The person's
  core admits it only with its own `cmc.reach.enabled`, names the requesting
  account and the application on it (`clientData.cmc.role: 'reach-child'`),
  forbids it to create accesses, webhooks or shared secrets, and lets only the
  person's own personal access change its permissions or expiry `[RST1]`,
  `[RST4]`, `[RST7]`. On a relationship with reach, every access created
  through the grant must name who it is for (`cmc-stamp-required`) `[RST5]`.
- **The person withdraws it alone.** A `consent/scope-update-cmc` carrying
  `features: { reach: false }` turns it off, keeping the relationship: the
  person's core deletes the reach accesses of the grant first, then the
  requester's copy and record follow; only a new accept turns it on again
  `[RCH4]`, `[RAS6A]`, `[RAS6B]`. Withdrawing the consent, narrowing the
  grant, and the end of the application's authorization on the requesting
  account end or narrow the reach accesses too `[RSW1A]`, `[RSW3A]`,
  `[RSW4A]`, `[RSW4D]`.
- **Where the authority sits.** The person's consent grant is the bound; the
  requesting account decides which of its applications may reach (the
  feature permission and the anchor, judged on the application's consent
  grant at each call for an OAuth session) `[RRM3]`; the operator decides
  whether the feature runs at all (`cmc.reach.enabled`, `false` by default;
  `cmc.reach.sameCoreOnly`, `true` by default), and every core of a platform
  must run that release before the switch is set on any of them. `actor`,
  the application's display name, is the requesting core's word about its
  own application.

What Pryv does not promise here: the roster ids are not confidential towards
an application that also holds the requesting account's personal token, and
they are not stable across an erasure and re-creation of that account or a
restore from an export made through the API (a core's own backup keeps them);
reach across cores only when the operator turns `cmc.reach.sameCoreOnly` off.

What stays yours: a consent text that names this term when your offer asks
for it, and a control in your account UI that turns it off.

## An account cannot consent to itself

Since open-pryv.io 2.0.0-rc.38 (merge `7aab1e85`,
https://github.com/pryv/open-pryv.io/issues/150) a `consent/accept-cmc`
whose offer was made by the accepting account itself (an open link opened
while signed in as the requester) fails with `failure.reason:
'cmc-self-accept-forbidden'` before any stream or access is created. The
check runs twice: the capability token is one of the account's own accesses
(checked before the offer is read), or the offer's requester identity is the
accepting account `[HA46]`, `[HA48]`, `[CN67]`; the same username on another
platform is another account `[HA47]`. Before rc.38 such an accept produced a
relationship of the account with itself. A self-relationship created earlier
is a single relationship access; deleting it with `accesses.delete` records
`content.withdrawal` on the accept event that created it and attempts no
delivery to a peer `[CN69]`, `[DH23]`; an ordinary relationship is not
mistaken for one `[DH24]`. The `@pryv/cmc` client
(3.19.0) exposes the id as `errorIds.SELF_ACCEPT_FORBIDDEN`.

## One counterparty per short name

From open-pryv.io 2.0.0-rc.99 (merge `3d87e585`). The per-peer streams
(`<scope>:chats:<peer>`, `<scope>:collectors:<peer>`), the choice of a
relationship access and the relationship record name a counterparty by a slug,
`<username>--<host>` without the port and with each `.` of the host as `-`:
`bob@clinic.example.com`, `bob@clinic-example.com` and
`bob@clinic.example.com:8443` share one. Two such counterparties of one
account shared its channel streams and its relationship key.

- **Refused when new.** A new relationship whose slug is another
  counterparty's is refused before anything is created or minted on the
  account that finds it: the accept trigger on the accepter's side, the
  incoming accept on the requester's. The other counterparty is one with a live
  relationship (any scope), the one a per-peer stream of the scope is stamped
  with, the one the relationship records of the scope name for a stream made
  earlier, or the account's own slug under another spelling: failure
  `cmc-counterparty-identity-conflict`, `detail.cause` `live-relationship`,
  `anchor-stream`, `relationship-record` or `own-identity`, never naming the
  other counterparty, not retried `[SLGC1]`..`[SLGC7]`, `[SLGCA]`, `[SLGCF]`,
  `[SLGCG]`, `[SLGCH]`. Two accepts racing on one scope give one relationship
  `[SLGCM]`, `[SLGCR]`.
- **Fails closed.** Accesses, streams or records that cannot be read, or (on the
  accepter's side) a per-peer stream that cannot be made, give
  `cmc-counterparty-conflict-check-failed`, retried, with no grant minted
  `[SLGCT]`.
- **What counts as the same counterparty.** The exact user name and host (case
  aside, one trailing dot of the host dropped, the port kept), or the same
  account verified on the same endpoint under another spelling `[SLGC3]`,
  `[SLGC4]`, `[SLGCO]`. Accepting again after a revoke works as before
  `[SLGC6]`.
- **The streams carry it.** Per-peer streams hold
  `clientData.cmc.counterparty: { username, host }`, written when they are
  created or next used; it outlives the relationship `[SLGC5]`, `[SLGCJ]`.
- **Limits.** Counterparties that already shared a slug keep the scopes they
  hold (a warning in the core's log names the accesses) `[SLGC9]` and each gets
  its own record `[SLGCC]`; an earlier stream with no record is taken on first
  use `[SLGC8]`; first come, first served: a lookalike that related first keeps
  the other out until the owner ends that relationship and, for streams already
  made, deletes them; a refused peer can infer that the account relates to a
  counterparty of that slug; two lookalikes accepting in two scopes at the same
  instant are not stopped.

For the consent record this means that a relationship, its channels and its
record belong to one counterparty, for every relationship made from that
release on, within the limits above.

## Who the counterparty is: identity bound to its endpoint

From open-pryv.io 2.0.0-rc.99 (merge `166dbb42`). In the handshake each side
names itself (`user@host`): the requester in the offer the accepter reads
through the invite link (`requesterUsername`, `requesterHost`), the accepter in
the accept (`from`) the requester receives. Up to 2.0.0-rc.98 that name was
taken as written, so any server could present itself as an account of another
host, in both directions: on the accepter's side the person's grant and its
token went to the impersonating server; on the requester's side a relationship
was recorded in a real account's name.

- **The identity is checked against the endpoint.** A core takes the
  counterparty's identity only when the endpoint the traffic uses (invite
  link, granted `apiEndpoint`, back-channel endpoint) is the one the named
  host's platform gives that user: this platform's own `service.api` for its
  own accounts; for another host, the `api` template it publishes at
  `https://<host>/reg/service/info` (then `https://reg.<host>/service/info`),
  which must sit on that host or `{username}.<host>`; or a pin in
  `cmc.trustedPeers` (`[{ host, api }]`, checked at boot). Nothing is
  provisioned, minted or delivered before `[CSPF1]`, `[CSPF3]`..`[CSPF8]`,
  `[CSPFE]`, `[PIDV1]`..`[PIDV9]`, `[PIDVA]`..`[PIDVF]`, `[CHID1]`..`[CHID3]`.
  There is no switch that turns the check off.
- **The grant must be minted for this account.** Before an incoming accept
  records, heals or re-pairs a relationship, the requester's core reads
  `access-info` with the granted token and requires the role
  (`counterparty`, or `member` for a membership), the exact identity it
  stamped on its own offer, the invite's scope and the named account
  (`cmc-incoming-accept-grant-mismatch`, permanent;
  `cmc-incoming-accept-grant-unreadable`, retried) `[CSPFG]`, `[CSPFH]`,
  `[CIAV1]`..`[CIAV4]`. A holder of an invite link can therefore no longer
  record a relationship in another account's name on a grant that account
  gave the holder.
- **The offer is the requester core's.** An offer counts only in the offer
  stream of its own invite link, and its identity fields are always stamped
  by the requester's core; no token, a personal one included, writes into an
  offer stream, and an app or shared access cannot grant a permission under
  `:_cmc:_internal` (`cmc-protected-stream-grant`) `[CSPF9]`, `[CSPFB]`,
  `[CSPFD]`, `[CMIN1]`, `[CMIN2]`, `[CHID4]`. Its app scope
  (`originStreamId`) is server-set too from open-pryv.io 2.0.0-rc.102 (see
  "One app-code on both sides" below).
- **Back-channels and replacements follow the verified endpoint.** The
  verified endpoint is stamped on new grants and back-channels
  (`clientData.cmc.counterparty.verifiedEndpoint`, server-owned); a
  back-channel on another endpoint is refused, and a newer accept ends an
  older grant only on the same endpoint `[CBCE1]`, `[CBCE2]`, `[CRGE1]`,
  `[CSPFF]`.
- **Failure ids** (permanent unless marked): `cmc-counterparty-unverified`
  (`detail.cause`: `invalid-claim`, `service-info-invalid`,
  `host-not-anchored`, `endpoint-mismatch`, `destination-refused`,
  `no-verifier`), `cmc-counterparty-verification-unavailable` (retried),
  `cmc-capability-offer-not-minted`, `cmc-back-channel-endpoint-mismatch`,
  `cmc-mint-identity-unavailable`, `cmc-protected-stream-grant`,
  `cmc-incoming-accept-grant-mismatch`,
  `cmc-incoming-accept-grant-unreadable` (retried).
- **Limits.** A core is still trusted about its own users: it can mint, on its
  own account, a grant naming any requester, and serve offers for its own
  accounts. Peer cores of earlier releases make no such check on their side.
  Relationships recorded before the release are not re-verified (an older
  grant is verified when its back-channel next arrives). Invites minted by an
  earlier release that could not stamp the requester's identity are refused at
  accept: they are issued again. An incoming accept costs one more
  `access-info` read, and each core must reach its peers' service information
  over https.

For the consent record this means that the accept event and the relationship
record name the account that actually holds the grant, for every relationship
made from that release on.

## What the access carries (as consent record)

Per [`access-versioning.md`](./access-versioning.md), fully snapshotted on
every update, including `clientData`. So:

- `permissions` = legally enforced scope at each version
- `clientData` = relationship metadata (counterparty, app, originating
  `consent/request-cmc` event id, optionally a copy of the consent text
  shown, by convention). From open-pryv.io 2.0.0-rc.94
  `clientData.cmc` names the counterparty and back-channel endpoints
  without their token, for every caller; the token-bearing URLs the
  core calls the other account with are a sealed server-only property
  of the access (`peerEndpoints`), bound to that access (a value copied
  onto another access does not open there), never returned, dropped
  when the access is deleted. An app that read the token from `clientData.cmc` takes the
  data-grant endpoint from the accept in its `:_cmc:inbox` instead
  (see "Who can read the grants an account received" below).
- `serial` chain = full audit of scope changes

A `consent/scope-update-cmc` that changes the permissions versions the access
as `accesses.update` does from open-pryv.io 2.0.0-rc.100 (merge `aecfef5a`): serial raised, the version before in the
history, `modifiedBy` the access that wrote the trigger, `accessRef` (the
current id) on the trigger beside `accessId` (the base id) `[CSER6]`, `[CSER7]`,
`[CSER12]`, `[MAAV1]`. Two decided on one serial: one applies, the other fails
with `stale-access-id` `[CSER8]`, `[CSER10]`, `[HSVR2]`; a delivery retried does
not write the permissions again `[HSVR3]`, `[RQSU1]`; a grant deleted meanwhile
is not written `[HSVR5]`, `[MAAV6]`. The access's history chain then mirrors the
negotiation history.

**Correction (2026-12-03).** Earlier versions of this note said so of every
release. Up to 2.0.0-rc.99 a scope update, and the repair of a relationship
access whose permissions differ, wrote the permissions in place: the serial did
not change and the version before was lost. For a scope changed that way the
demonstrable record is the `consent/scope-request-cmc` / `consent/scope-update-cmc`
events and the audit trail (`accesses.changed`), not the access history;
`accesses.update` by the owner was versioned throughout.

### Naming an updated access in a consent trigger

The API gives an updated access's id as `<base>:<serial>`. From open-pryv.io
2.0.0-rc.100 (merged on master `08401ce4`):

- **Withdrawal** (`consent/revoke-cmc`, and the write gate): the base id
  designates the access, any serial, current or not `[CSER1]`..`[CSER3]`; a value
  that is no reference designates nothing `[CSER5]`, `[ACRF2]`. From 2.0.0-rc.10
  the trigger failed (`cmc-revoke-counterparty-access-not-found`) and the
  relationship stood, with no sweep for a membership; `accesses.delete` worked.
- **Scope update**: the current serial or none (`stale-access-id` otherwise,
  nothing changed) `[CSER4]`; refused since 2.0.0-rc.21 when given with one.
- **Group accounts**: a membership narrowed with `accesses.update` is swept
  `[CSERG2]` (nothing was swept since 2.0.0-rc.53; a membership narrowed before
  the upgrade is swept at its next update `[CSERG5]` or revocation, else its
  accesses last until they expire); a member access updated by the patient is
  deleted and read back by its base id `[CSERG3]`, `[CSERP1]`..`[CSERP4]`.
- **Detach keep list**: see `delegation-model.md`.
- **Accesses made through a grant** (a group member's included) are narrowed
  with it by a scope update, deleted when nothing is left `[CSERG6]` (merge
  `aecfef5a`); they kept the withdrawn reach until their expiry or the end of
  the relationship before.

## Same-account / non-cross-account consent

For single-platform deployments where consent is given by the user to the
operator's app (not to a third party), the same primitive applies but
simpler: the user creates an access for the app through the auth flow
(the `/auth` page of the account app, app-web-user-account);
clientData can carry the consent text shown; permissions encode the scope.
No `consent/*` events needed (the negotiation IS the local auth flow).

## OAuth2 authorization consent screen (delegated-app grants)

Since `open-pryv.io 2.0.0-rc.8` (`components/oauth2/`), a delegated app can
obtain access through a standards-based OAuth2 authorization-code + PKCE flow
whose consent step is a **granular consent screen**. `GET /oauth2/authorize`
requires `scope` to be exactly one `cmc:<offer-name>` reference, resolves the
client's registered consent offer, and hands the offer's per-permission set +
consent texts to the authorization UI inside a signed state parameter
(`components/oauth2/src/routes/authorize.ts`). The user can untick individual
permissions to downgrade the grant; on accept, the kept subset
(`grantedPermissions`) is validated ⊆ the signed offer and Pryv mints the app
access from it (`components/oauth2/src/routes/accept.ts`). The **durable
consent record is the same primitive as CMC**, a cross-account data-grant
access, versioned and revocable (revoking it collapses the app's refresh
chain), so demonstrability and withdrawability rest on the access + its
history exactly as for the flows above.

**Operator-registered (registry) clients, since open-pryv.io 2.0.0-rc.68.**
A client the operator registers with `bin/oauth-client.js create-registry`
reads its scope through an installed OAuth extension's grammar, not through a
`cmc:` offer. Its durable consent record is an app access named
`oauth-grant:<clientId>` on the user's own account (no counterparty account):
versioned and revocable like any access, holding the granted permissions and
the restrictions the owner sets. Whatever the grammar says, the core refuses
account and system streams, `*`, level `manage` and two permissions on one
stream, and forbids `webhooks`, `secretSharing` and (since rc.70)
`accessCreation` unless the operator allows them per client. A re-consent
shows what the app already holds and sets the grant to exactly what the user
ticks; a change of subject (username to pseudonym or back) must be
acknowledged. Withdrawal and narrowing reach the app at once: deleting the
grant deletes its live sessions and the accesses they created (rc.64), a
narrowed grant re-cuts every live session (rc.68) and the accesses sessions
created (rc.70). The session minted at consent is written by the system
(`createdBy: system`), so the consent is recorded by `oauth.consent.granted`
plus the grant's own create or update row, not by an `accesses.create` row.
A client identified by a client metadata document (rc.74, opt-in) gets its
reach from the operator's template, never from the document. The record
names the app: the grant and every session carry `clientData.oauth.client`,
`{ name?, origin: "operator" }` for a client the operator registered (since
rc.80; the registered name, never one from a request) and `{ name?, host,
url, origin: "metadata-document" }` for a metadata-document client (since
rc.74, `origin` since rc.80). The stamp is written by the server and refused
by `accesses.update`; a grant made before rc.80 gains it at its next consent,
its sessions at their next refresh. See `UPDATE-TRIGGERS.md` B.9 (walks of
2026-11-09 and 2026-11-12).

**Launch context, from open-pryv.io 2.0.0-rc.110.** A registry client may
name the context it was started from (`launch`), verified by the installed
extension's `verifyLaunch` hook; the consent made with it records the
verified context on the sessions (`clientData.oauth.launch`, server-owned,
answered to the account's personal access only), a launch serves one consent,
and one bound to an account is refused to any other before anything is
written `[OLNC7]`, `[OLNC8]`, `[OLNC15]`, `[OLNC16]`. The grant itself (the
consent record) is unchanged. **Lineage and the cross-account namespace, from
open-pryv.io 2.0.0-rc.111**: sessions and
the accesses they create record their lineage (`clientData.oauth.lineage`,
server-owned), and an access under a registry client's consent reads, lists
and writes nothing under `:_cmc:`, whatever its permissions; its entries on
app scope streams, offered only with `relationshipReach: allowed`, designate
the relationships it may reach (above, "The `reach` term") `[RFO8]`,
`[RFO13]`, `[RFO18]`.

Evidence surface: OAuth2 authorization activity is in the audit trail since
open-pryv.io `07b6d3b6` (`oauth.*` events: consent shown / granted / refused
with a reason, code exchange, token issued / refreshed / revoked /
reuse-detected / exchanged, introspection; user-less events go to syslog).
*(Correction 2026-11-09: this note said the emission was a no-op stub; that
was true before `07b6d3b6`, July 2026.)* The access and its version history
remain the durable record; the audit trail shows who decided what, and when.

## Per-permission annotations on a consent request

Since 2026-09 an offer or request can state what each permission means to the
user, not only which permissions are wanted. Two display-layer annotations,
carried in the consent layer and stripped before an access is minted
(`components/business/src/accesses/permissionSet.ts`):

| Annotation | Meaning for the consent screen |
|---|---|
| `mandatory: true` | required: the entry is ticked and cannot be unticked |
| neither flag | optional, offered pre-selected (the user opts out) |
| `optIn: true` | optional, offered NOT pre-selected (the user opts in) |

`optIn` is the Recital 32-aligned choice for an optional permission where
consent is the lawful basis, since a pre-ticked box is not consent. The two
annotations cannot be combined on one entry. `optIn` never changes what may be
granted, only how the screen opens, so the grant rule (`checkConsentGrant`)
returns the same verdict with or without it.

⚑ **The same granularity now covers the ORIGINAL auth-request path**, which
previously had no consent layer at all and, more importantly, **no server-side
check**: the accept stored whatever token the authentication page posted. An
auth request may now carry a `consent` object, and when it does, the accept
(`components/api-server/src/routes/reg/consentCheck.ts`) reads the access that
was actually created and validates it against the offer with the same
`checkConsentGrant` the CMC and OAuth2 paths use. One rule, three call sites.
A check that cannot be performed (the user's core unreachable, storage down)
is refused with `503 consent-check-unavailable` rather than accepted, so an
unverifiable grant is never waved through. Requests without a `consent` object
keep their previous behaviour exactly, including the opaque-token contract.

**CMC consent invites inside the auth request** (open-pryv.io 2.0.0-rc.32,
`6496ffbb`). The same auth request may carry `cmcInvites`: 1 to 8 entries
`{ capabilityUrl, mandatory?, for? }` (`for: 'self'` by default, or
`'target'` for an account the user manages through delegation), validated at
creation (`400 invalid-parameters` otherwise), stored normalised and echoed on
the 201 answer and the NEED_SIGNIN poll `[RCI1]`, `[RCI2]`, `[RCI6]`. From
open-pryv.io 2.0.0-rc.36 (`1420fe72`,
https://github.com/pryv/open-pryv.io/issues/147) an entry may also carry
`accessName` (1 to 256 characters): the name of the data grant the person
mints by accepting that invite, so the requester chooses how the consent is
named among the person's accesses. It is stored as sent, echoed with its entry
only, and passed by the authentication page to the accept; the core never uses
it, and a request with a malformed one is refused before anything is stored
`[RCI10]`, `[RCI11]`. The
authentication page answers each invite on its own, never implied by
approving the app access: it decides, accepts the approved invites, then
grants the app access, and answers declined invites with
`consent/refuse-cmc`. A declined mandatory invite ends the request `REFUSED`
with `reasonId: 'REFUSED_MANDATORY_CONSENT'`; a mandatory invite that could
not be accepted, with `reasonId: 'MANDATORY_CONSENT_FAILED'` (the reference
account app, app-web-user-account 0.11.0, tests `[ACI2]`, `[ACI14]`). With
`ACCEPTED` the page posts one outcome per invite under `cmcInvites`; the core
checks number and shape before any write, refuses them on any other status or
on a request that carried no invites, stores them as `cmcInviteOutcomes`
(never read from the posted body, so a poster cannot write the stored field
directly) and serves them back as `cmcInvites` in every ACCEPTED answer
`[RCI3]`, `[RCI4]`, `[RCI5]`, `[RCI7]`, `[RCI8]`, `[RCI9]`. The outcomes are a
hint: the consent record is the accept event (and the requester's own inbox),
exactly as for an invite accepted on its own page, and `mandatory` is enforced
by the authentication page, not re-checked by the core. The capability URLs
stay in the request, which lives in the core's memory only (at most one hour)
and is readable by the poll-key holder, as the rest of the request is.

## Gates on access-state-mutating consent triggers

CMC's access-state-mutating lifecycle triggers are gated server-side. Two
distinct gate shapes, chosen per trigger by what's at stake:

- **`consent/accept-cmc` (mint a new data-grant access)** and
  **`consent/scope-update-cmc` (widen an existing data-grant)** require a
  **personal access token** (an access minted by the standard
  `/auth/login` sign-in flow). App- and shared-access tokens are rejected
  by the server with `400 invalid-operation` +
  `error.data.id === 'cmc-accept-requires-personal-token'`. Personal tokens
  are only issued via the login flow, so requiring one at the moment a
  mint/widen trigger is written means the user is, by construction, signed
  in and present. The previous design accepted the trigger from any access
  carrying stream-write permission, which opened a scope-escalation path
  where an app holding a narrow `:_cmc:apps:<app>:*` permission could
  drive the orchestration to mint an arbitrarily broader data-grant
  access on the user's account from a colluding requester's offer, without
  a consent UI ever being shown to the user.

  The accesses the plugin mints itself are exempt only for the one type
  each delivers: the invite link's capability access for
  `consent/accept-cmc`, the relationship access (`role: counterparty`) for
  `consent/scope-update-cmc`. Up to open-pryv.io 2.0.0-rc.101 a relationship
  access holding `contribute` could also write a `consent/accept-cmc` on
  the account it was minted on, stored and handled as that account's
  accept with only the handler's permission check left to refuse it; from
  2.0.0-rc.102 (`099ee44e`, `262ee92b`)
  any other accept or scope update they write is refused at write
  (`cmc-accept-requires-personal-token`, nothing stored), and a
  `consent/refuse-cmc` a relationship access (counterparty or membership)
  writes outside `:_cmc:inbox` is refused (`cmc-event-type-not-allowed`)
  `[CMCAUTH-ACC-CP]`, `[CMCAUTH-CAP]`, `[CMCAUTH-CP]`, `[ZFRF1]`, `[ZFRF2]`.
  The same release judges an accept or scope update re-run by the retry
  loop as on its first run: against the access that wrote it (rebuilt from
  the stored trigger's `createdBy`; deleted, expired or narrowed since:
  `cmc-insufficient-permissions`, not retried) and, for an accept sending
  `grantedPermissions`, against the offer under the stream tree
  (`cmc-granted-permissions-not-subset`) `[HARP1]`..`[HARP3]`, `[ZKRW1]`,
  `[ZKRW2]`. Before, a re-run skipped both checks. Forced streams
  (`forcedStreams`, accesses migrated from v1) are server-owned on a scope
  update: one sent is ignored, the grant's are kept `[ZKFS1]`..`[ZKFS3]`.

- **`consent/revoke-cmc` (delete a data-grant access)** uses the standard
  Pryv access-permission gate, NOT a token-class check. `handleRevoke`
  runs `triggerAccess.canDeleteAccess(target)` (the same primitive
  `accesses.delete` enforces, which honours the `selfRevoke` feature
  permission on the target access). This means:
  - personal tokens always pass;
  - the relationship's data-grant access can self-revoke (default
    `selfRevoke: allow`), so an app holding only the relationship-access
    can terminate the relationship without bouncing through Pryv's auth
    pages, matching the natural access-management model;
  - app tokens that created the target can revoke it;
  - from open-pryv.io 2.0.0-rc.97, an app access holding `contribute` or `manage` on the
    relationship's scope stream may end a `counterparty` relationship
    of that scope (never a membership seen from the group's side,
    whose end stays an administrator's act; never through a shared
    access, so a membership cannot end the group's patient
    relationships). The relationship accesses the plugin mints are
    created by the system, not by an app, so without this rule only a
    personal token could leave them (a member's app leaving its group);
    `read` and `create-only` do not suffice, and an app holding `*` at
    `contribute` or `manage` covers every scope stream, so it may end
    every relationship of the account `[HRAP6]`, `[HRAP7]`. One
    predicate serves the write gate and the handler;
  - anything else fails with
    `error.data.id === 'cmc-revoke-forbidden'`. From open-pryv.io
    2.0.0-rc.96 the refusal
    happens when the trigger is written (`403 forbidden`, nothing
    stored), `cmc-revoke-forbidden` is no longer retried, and a revoke
    replayed by the retry loop is judged against the access named by
    its `createdBy`, refused when that access is gone or expired
    `[RVGT1]`, `[RVGT2]`, `[HRRP4]`, `[HRRP5]`, `[HRRP8]`, `[RQRF1]`.
    Up to the release before, the check ran after the write, its
    failure was treated as retryable, and the retry loop replayed the
    trigger without the writer, skipping the check: any app or shared
    token able to write in a `:_cmc:apps` scope could end any
    relationship or membership of the account by access id
    (integrity and availability; no data read).

  Revoke is a contraction, not an escalation, the access being deleted
  bounds the impact, so user-presence at the moment of revocation is not
  needed for the security property to hold. Operators who set
  `selfRevoke: forbidden` on counterparty accesses at mint time keep the
  explicit deny path; the existing feature-permission contract carries
  over unchanged.

- **Tokens obtained through account delegation: accept allowed with
  lineage, request and scope-update refused.** A delegate token is
  `personal`-class, so it passes the personal-token gate on
  `consent/accept-cmc`. Since open-pryv.io 2.0.0-rc.30 (`9ba9c78c`) that
  accept is no longer refused: the data grant it mints records the
  delegation lineage (`clientData.delegation = { kind: 'delegated-child',
  relId, delegate, viaAccessId }`, taken from the authenticated token,
  reported by `access-info`) `[DCH15]`, and the accept event carries
  `content.approvedBy = { delegate: { username, hostSlug }, relId }`,
  stamped by the server (a client-supplied value is dropped on create, an
  update keeps the stored one; an owner's accept has none) `[DCH16]`. The
  grant ends with the delegation: detach deletes it and the requester
  receives `consent/revoke-cmc` `[DCH18]`, unless the account holder keeps
  it in the detach review (open-pryv.io 2.0.0-rc.31, see
  `context/delegation-model.md`). Since rc.31 the same server-owned rule
  covers the two markers that review writes on the accept event,
  `ownerConfirmedAt` and `withdrawal`: by any token, dropped on create,
  kept as stored on update, never added by an update `[DCH24]`,
  `[APB08]`..`[APB12]`; `withdrawal` is now also written on the other
  teardown paths (see the Art.7 withdrawability paragraph below) and is
  protected the same way `[CN58]`. An app or shared access the delegate
  granted is still refused on accept by the personal-token gate above.
  Writing `consent/scope-update-cmc` or `consent/request-cmc` (publishing
  an offer, whose capability and back-channel accesses are written outside
  the lineage-stamping path) is still refused to a delegate token and to
  any access granted through a delegation: `400 invalid-operation` +
  `error.data.id === 'delegation-grant-requires-owner'`, before the content
  is validated `[DCH14]`, `[DCH17]`, `[DDG01-03]`. Up to 2.0.0-rc.101
  `events.update` escaped this rule (a type changed into one of these two,
  an offer the account holder wrote edited in place); from open-pryv.io
  2.0.0-rc.102 (commits `1639bcf2`, `07e62c93`) it is refused the same way `[DDG05]`, `[DUPG4]`, `[DUPG5]` (see
  `context/delegation-model.md`). The same rule refuses
  OAuth2 consent (`POST /oauth2/authorize/accept` answers `403
  access_denied`) `[OE27]`. Only the account holder, signed in genuinely,
  publishes offers, widens grants and gives OAuth2 consent; revoke is not
  affected.

- **An offer may require a verified email address** (open-pryv.io
  2.0.0-rc.88, `e9d6aca8`): with
  `request.requireVerifiedEmail: true` the accepting account's core refuses
  `consent/accept-cmc` while that account's primary address is not proved
  (trigger `failed`, reason `cmc-verified-email-required`, no detail, not
  retried, nothing sent to the requester; the link stays usable) `[RVE7]`,
  `[RVED]`. It is checked before anything is created and again once the
  grant exists `[RVEA]`, and refuses when the check cannot run `[RVE8]`. The
  address is that of the account the accept is written on, also when a
  delegate accepts `[RVEF]`. The offer must ask to read the address
  (`:system:email`), so your requester never learns that an account has a
  proved address without being granted it `[RVE2]`. **What it is not:** a
  guarantee to you as the requester. The condition is enforced on the
  accepter's side, and a person determined to can answer a link with a grant
  made by hand. Read the `verification/email` event through the grant each
  time you rely on the address `[RVEJ]`; a later change of address does not
  end the consent. Making a consent conditional on a verified address is
  your decision to justify (GDPR Art.7(4)), as for `mandatory`.

Apps that hold only an app- or shared-access token (e.g. a third-party
patient app that received its access via `/auth/access`) delegate **accept**
+ **scope-update** to Pryv's authorization web pages via the `/cmc-accept`
and `/cmc-scope-update` hand-off routes (`pryv.cmc.requestAccept` +
`pryv.cmc.requestScopeUpdate` in `@pryv/cmc` ≥ 3.9): the user
authenticates with their own credentials on Pryv's trusted surface, the
trigger is written with the fresh personal token, and the result is
returned to the calling app. The authoritative consent UI lives on
`app-web-auth3` (the pages render the offer / scope-change details
client-side), so a compromised or malicious app cannot fake what the user
is consenting to. **Revoke needs no hand-off**, the access-permission
gate accepts the relationship's own data-grant access directly.

## Who can read the grants an account received (trust boundary, shipped)

When a person accepts your invite, the requester's account records the
accept in its `:_cmc:inbox` stream, and that record keeps the endpoint
of the data grant (`content.grantedAccess.apiEndpoint`, token included)
on purpose: it is how a requester app (`waitForAccept` in `@pryv/cmc`)
opens its connection to the person's data. So an access holding `read`
on `:_cmc:inbox` holds the token of every data grant the account has
received. Grant that permission only to apps you would trust with all
of them; a narrow `:_cmc:apps:<app>` permission does not reach the
inbox. (`components/cmc/src/handleIncomingAccept.ts` inbox mirror,
`credentialStashHook.ts`, which scrubs other credentials but
deliberately leaves this one.)

Since open-pryv.io 2.0.0-rc.53 an offer cannot ask for that inbox: a
`consent/request-cmc` whose `request.permissions` names the accepter's
`:_cmc:inbox`, the `:_cmc:_internal` subtree, a chats or collectors
stream or the `:_cmc:apps` root is refused at write
(`cmc-invalid-event-content`) and again by the accepter's core at
accept (`cmc-offer-stream-not-offerable`) `[CN71]`, `[MB35]`, `[VC09]`.
`*` and the accepter's own `:_cmc:apps:<app>[:<path>]` streams stay
offerable; `*` never reaches the inbox nor the internal subtree.

## Plugin-managed regions are closed by every spelling of an id (2.0.0-rc.56)

The plugin-managed regions of the `:_cmc:` namespace (`:_cmc:` itself,
`:_cmc:inbox`, the `:_cmc:_internal` subtree, the plugin-owned `chats` /
`collectors` segments) are closed to user writes for every token, the owner's
personal token included. Since open-pryv.io 2.0.0-rc.56:

- every guard judges the stream an id resolves to: the store-prefixed form
  (`:local:<id>`, which addresses the same stream as `<id>`) is canonicalised
  before the reserved and internal write / read guards, the reserved-parent
  check, the member-access permission check and the scope-update partition
  `[CNRP7]`, `[CNM2A]`, `[CNM2C]`;
- a `streams.create` or a move whose parent is inside a plugin-managed region
  is refused (`400 invalid-operation`, `cmc-reserved-stream`), a
  plugin-managed stream cannot be moved or trashed, while `:_cmc:apps` and the
  user-created streams under it keep taking children `[CNRP1]` to `[CNRP5]`,
  `[CRPP1]`, `[CRPP2]`, `[CSU02]`;
- the retry worker dispatches only records the server wrote (author, stream
  and type checked); any other record found in the retry stream is retired
  `failed-permanent` (`cmc-retry-foreign-record`) without being run
  `[RQ32]`, `[CNM2B]`, and a retried accept the server authored is refused
  (`cmc-retry-system-authored`) `[RQ30]`, `[RQ31]`.

Before rc.56 a store-prefixed spelling was not recognised by these guards and
the parent of a new or moved stream was not checked, so the closure held only
for requests using canonical ids. The same canonicalisation covers the account
fields (see the `gdpr.Art.32` access-control bullet) and the `:_delegation:*`
namespace (`context/delegation-model.md`).

## Calls to a counterparty: destination guard (2.0.0-rc.56)

Consent deliveries, chat, revocations, scope updates, the capability read of
an accept, delegation notices and OAuth revocation notices go to URLs the other
side supplies. Since open-pryv.io 2.0.0-rc.56 such a call is refused, before
any connection, when the host is or resolves to a loopback, private,
link-local or otherwise reserved address (the address rules of webhooks,
checked again at connect time), when it uses `http:` (unless
`cluster.allowInsecurePeerUrl`) or carries credentials, and when the answer is
a redirect or larger than 1 MiB `[PFR1]`..`[PFR7]`, `[CO22]`. The platform's
own host names (the host of `core.url`, `dns.domain` and below, the
`service.api` host) are always allowed, never an IP literal by that rule
`[PFR8]`; private peers, and a private `core.url` literal, are listed in
`cmc.allowedPrivateHosts` (host names, IPs or CIDR ranges, the grammar of
`webhooks.allowedPrivateHosts`; unusable entries reported at boot) `[PFR3]`,
`[PFR9]`.

A refused delivery is permanent and never queued: the trigger reports
`cmc-handler-destination-refused` (or `cmc-capability-destination-refused`
when an accept's offer read is refused), and an accept whose delivery is
refused removes the data grant it had created, as for a rejected one
`[CO20]`, `[CO21]`, `[CO23]`, `[HA08b]`, `[HA08c]`, `[HC13]`, `[HR41]`,
`[RQ33]`, `[HMA16b]`, `[MR44b]`. Consequence for the withdrawal claims: a
revoke notice to a refused destination is not re-sent by the retry loop (see
"Delivery of the notification" below). Code:
`open-pryv.io/components/business/src/outbound/peerFetch.ts`.

## Closed deployments: `cmc.allowedPeerHosts`, and the audit of counterparties

From open-pryv.io 2.0.0-rc.100 (merge `75f08e4d`). Default `null`: no restriction. A list, even empty, limits consent,
chat and system exchanges to this platform (always allowed) and the listed
identity hosts (the host of `user@host`, port included, exact) `[CAPH1]`,
`[CAPH2]`.

- **Both directions, decided before anything is read**: an invite of another host
  is neither accepted nor refused, an accept coming from one is refused, nothing
  is delivered to or taken from one; `cmc-peer-host-not-allowed`, not retried
  `[CAPH5]`, `[CAPH7]`, `[CAPH8]`, `[CAPHD]`, `[CAPHG]`, `[CAPHK]`, `[CAPHL]`,
  `[CAPHN]`. What such a counterparty writes in `:_cmc:`, or creates or changes
  through its grant, gets `403`; so does what an access it made through its grant,
  before the list included, writes there `[CAPHB]`, `[CAPHH]`, `[CAPHO]`, `[CAPHS]`,
  `[CAPHU]`. An OAuth consent offer on such a host: `invalid_scope`, not read
  `[CAPHP]`.
- **A withdrawal is never in the way**: a relationship with an excluded host stays
  readable and either side revokes it, notice delivered and enforced (queued ones
  included) `[CAPHA]`, `[CAPHF]`, `[CAPH9]`. The revoke such a counterparty sends is
  kept without its text, and one that would end nothing is refused `[CAPHR]`,
  `[CAPHT]`.
- **What it is not**: the access the counterparty holds keeps its data permissions
  until revoked, and `accesses.update` still changes them; first contact may reach
  `<label>.<listed host>` before the claimed identity is refused `[CAPH6]`,
  `[CAPH3C]`; it does not decide the lawfulness of a transfer.
- **Fails closed**: a value that is no list refuses the start and reads as an empty
  list `[CAPHI]`, `[CAPH1]`; a handler without its policy refuses `[CAPHJ]`.
- **`node bin/admin.js cmc audit-peers`** (per core, read-only): relationships whose
  counterparty does not verify against the host it names, relationships recorded
  before that check existed included, and those outside the list; `unpaired` ones
  (no endpoint recorded) are listed for review, not as findings. No token is read or
  printed `[CMAP1]`..`[CMAP8]`. Recorded in the platform trail, counts only.

In the same merge: names that hold a double hyphen (an account `ab--cd`, a punycode
host) can consent; the short name escapes the run, every existing stream id is
unchanged and no two counterparties share one through it `[SLGE1]`..`[SLGE3]`,
`[SLGEA]`. And no token, a personal one included, writes in `:_cmc:_internal`
(`403 cmc-protected-event-write`) `[CAPHV]`.

## Group accounts: members acting under a patient's grant

Shipped in open-pryv.io 2.0.0-rc.53 (release commit `61fb28dd`);
tracked at https://github.com/pryv/open-pryv.io/issues/158. The
workforce side (membership, mint, sweep, trust model, versions) is
described in
[`workforce-access-patterns.md`](./workforce-access-patterns.md),
Pattern 3. What it means for the consent record:

- **The patient consents to the group, and the grant is delegable.**
  The invite sets `request.accessType: 'app'` (since open-pryv.io
  2.0.0-rc.9), so members of the group can each be given a
  short-lived access derived from the patient's grant. The reference
  account app's consent page says so in one line when an offer is
  delegable, from its first release after 0.21.0
  (app-web-user-account); a deployment with its own consent UI writes
  that notice itself. The patient's record stays the accept event and
  the grant, as for any CMC consent.
- **Each member access is visible on the patient's account.** It is a
  child of the grant (`createdBy` = the grant), named by the server,
  and its `clientData.cmc` names the member and the group: the
  group's core sends only the member, and the patient's core adds the
  group, the grant id, the scope and the app code from the
  authenticated grant `[GA10]`, `[MB10]`. No client can write any
  other `clientData.cmc` on an access (`cmc-member-stamp-invalid`,
  `cmc-clientdata-cmc-forbidden`), and no update can remove it
  (since 2.0.0-rc.53 `clientData: null` or a `cmc` key in an update
  is refused) `[MB11]`..`[MB13]`. Every call it makes is audited
  under its own id.
- **Withdrawal ends the member accesses.** A patient who withdraws, on
  any teardown path (`accesses.delete`, `consent/revoke-cmc`, the
  reference account app, the group's revoke), removes the grant and
  every access derived from it (the cascade of 2.0.0-rc.52, which the
  patient's core needs) `[GA24]`.
- **Membership is itself a consent relationship**, between the
  member's account (requester, `request.membership: true`) and the
  group's account (accepter, by the owner's or an administrator
  delegate's token; a delegate cannot approve their own membership).
  The membership access never carries a feature permission, is never
  delegable and never reaches the group's `:_cmc:inbox`, which the
  server enforces at write and at accept
  (`cmc-membership-permissions-invalid`) `[GA02]`, `[MB31]`. It
  records who approved it and what was asked
  (`clientData.cmc.membership = { approvedBy, requestedScopes }`)
  `[GA01]`, `[MB32]`.
- **Gate.** `consent/member-access-cmc` may be written through a
  membership access only (the group's personal and delegate tokens
  are refused too, `cmc-member-access-not-member`); the minted
  permissions must name data streams within the patient's consent grant
  as it stands when the member asks (from open-pryv.io 2.0.0-rc.110, read
  on the patient's core through the grant: the offer as accepted plus the
  patient's later scope changes; before, the offer as first accepted), and
  the patient's core re-checks them against the grant `[GA12]`,
  `[GA15]`, `[GAB1]`, `[GAB2]`. A membership access is not exempt from the personal-token
  gate: it cannot accept patient invites nor widen grants on the
  group's behalf `[GA01]`. A membership a delegate approved is not a
  delegate token for the patient invites the member publishes
  `[DDG04]`.
- **The group's records are the owner's.** An app or shared access, a
  membership included, cannot update or delete a
  `consent/member-access-cmc` or `consent/member-revoke-cmc` event,
  nor delete an inbox or internal event (`cmc-protected-event-write`)
  `[GA42]`, `[CHD1]`. From open-pryv.io 2.0.0-rc.92 an internal event
  answers `events.update`, `events.delete` and `events.deleteAttachment`
  with `404 unknown-resource` for every access, personal included, as
  `events.getOne` does; inbox events and member records keep
  `cmc-protected-event-write`, and `events.deleteAttachment` applies the
  same refusals as `events.delete`. From open-pryv.io 2.0.0-rc.97 the relationship records join the
  protected set, and a membership can no longer delete or trash a chat
  message.
- **Member replies on patient chats** (open-pryv.io 2.0.0-rc.97). A membership with `contribute` or
  `manage` on the chat stream of a patient of its teams may write a
  `message/chat-cmc` there; the group's core relays it to the patient
  as the group, with `sentBy = { username, host }`, the member, stamped
  from the membership (a client `sentBy` or `from` is dropped). The
  patient's core keeps `sentBy` only as two plain strings, and drops a
  `sentBy` naming itself or one of its own members, so a patient cannot
  make a message read as written by a member of the group `[MBCHA]`.
  Every other
  member chat, any member chat update, alerts and acks stay refused
  (`cmc-member-channel-not-supported`); a per-membership budget
  (`cmc.memberAccess.chatBurst`, `chatRatePerMinute`) answers `429`
  `cmc-member-chat-rate-limited`. `sentBy` is the group core's claim
  about its member, of the same trust as the member stamp on a member
  access; a patient core of an earlier release stores it unchecked.
- **What a member's reply discloses: `memberAttribution`** (open-pryv.io
  2.0.0-rc.99, merge `b78613c3`). The group chooses, with
  `account.setGroupSettings` (`PUT /<username>/account/group-settings`; read
  with `account.getGroupSettings`; the owner's or a delegate
  administrator's personal token only; both methods audited, every change
  kept as a version of the account field), what `sentBy` the patient
  receives: `member` (the default, also for a group that never set it:
  `{ username, host }`), `pseudonym` (`{ pseudonym }`, `mp_` and 22
  base64url characters, an HMAC-SHA256 of the member's identity under a
  random per-group key held in a hidden plugin stream no API returns:
  stable for one member across the group's patients, unrelated between
  groups) or `none` (no `sentBy`) `[MSBA1]`..`[MSBA5]`, `[MSBA8]`,
  `[SBPS1]`..`[SBPS4]`, `[SBPS9]`. The group's own copy always keeps the
  member's account, with `sentBy.disclosure`, so the group maps a pseudonym
  back on its own chat streams. The mode is applied when the member writes
  and delivery follows what the message recorded; a setting or key that
  cannot be read refuses the write, and an unknown stored setting reads as
  `none` `[SBPS5]`, `[SBPS6]`, `[SBPSB]`. The patient's back-channel access
  reads the forwarded shape only `[MSBA7]`, `[SBPSC]`; a receiving core
  keeps a well-formed `{ pseudonym }`, drops a malformed one, and drops one
  delivered to an account that is itself a group `[SBPS7]`, `[SBPS8]`. The
  format is in event-type catalogue 1.6.0 (published with the release:
  `message/chat-cmc` `sentBy` gains `pseudonym` and `disclosure`, additive)
  `[MSBA6]`; a core still validating against an older catalogue refuses a
  pseudonym, and the group's core then sends the message once more without
  `sentBy` `[SBPSD]`, `[MSBAA]`. Not covered: the access a member opens on a
  patient's data still names the member; a group restored from a backup gets
  a new key (new pseudonyms).
- **A counterparty changes only the messages it wrote** (open-pryv.io
  2.0.0-rc.99, `011b1314`). A counterparty access (the peer's back-channel,
  or the grant the requester's core delivers through) may update, trash,
  delete, or add or delete attachments of a chat or system message
  (`message/chat-cmc`, `notification/alert-cmc`, `notification/ack-cmc`,
  the scope request and update) or of any event on a `chats` /
  `collectors` stream only when it created it (`createdBy`, any serial or
  caller id); otherwise `403 forbidden`, `cmc-counterparty-not-author`
  `[CPWR1]`, `[MSBAB]`, `[MSBAC]`. Before, the patient's core could edit or
  trash a group member's reply on the group's copy, and such an edit
  re-stamped its `content.from` as the patient. Permission levels are
  unchanged; every delivery between cores is a create.
- **The relationship record** (open-pryv.io 2.0.0-rc.97). For each accept it processes, the
  requester's core (single-use and open-link invites; the member's core
  for a membership, `membership: true`) keeps one
  `consent/relationship-cmc` event per (scope, counterparty) on the
  invite's stream: `counterparty`, `scopeStreamId`, `appCode`,
  `inviteEventId`, `mode`, `features`, `state` (`live` / `ended`),
  `acceptedAt`, `endedAt`, `endedBy` (`self`, `counterparty`,
  `unknown`). No endpoint, token or access id. Written as `system` with
  history kept; a client create is refused for every token, an update or
  delete for app and shared accesses (`cmc-protected-event-write`).
  Readable by any access that reads the stream, which gives a group's
  members the roster of an open link; it tells a member nothing a
  single-use invite's `acceptedBy` did not already (who accepted, the
  invite, the state). Relationships accepted before that release have
  none, and none is written for them later.
- **A single-use invite pairs one relationship, retries included**
  (open-pryv.io 2.0.0-rc.101, master `715f193d` and `b0b46f97`). A
  consumed single-use link records
  which relationship consumed it (an opaque reference in the capability's
  `clientData`, no access id), and an accept, delivered or retried by the
  requester's retry loop, passes on it only for that relationship; any
  other is refused `cmc-capability-consumed` before anything is written
  `[CAR2]`, `[IA36]`..`[IA45]`. Before, a retried accept skipped those
  checks: retried after another account had consumed the link, it made a
  second relationship on a link meant for one. An accept refused that way
  after its relationship was made (two accepters side by side, or a
  handling cut while another account took the link) has that relationship
  ended by the requester's core: record `ended` with `endedBy: 'self'`,
  the access holding the losing accepter's grant deleted, then a
  `consent/revoke-cmc` sent to the accepter (queued when its core is
  down), whose core deletes the grant and records `withdrawal.by:
  'peer-revoke'` on its accept `[CAR4]`..`[CAR7]`, `[IA46]`..`[IA55]`.
  The invite, the link and the winning relationship are untouched. An
  accepter core older than 2.0.0-rc.19 receives the revoke but keeps the
  grant. The same release records an accept received through an invite
  link before handling it, so the retry loop finishes one whose handling
  was cut (relationship, link consumed, invite stamped, inbox copy,
  back-channel, each once) `[CD40]`..`[CD43]`, `[CAR1]`, `[CAR3]`; not
  covered: a requester core down longer than the accepter's retries
  (about 22 minutes), after which the accepter releases its grant as
  before.
- **One app-code on both sides** (open-pryv.io 2.0.0-rc.98). The accepting account's data grant took its
  `clientData.cmc.appCode` (and its default access name) from the request's
  self-declared `requesterMeta.appId`, while the requester's side took the app
  segment of the stream the request was published on, so one relationship could
  name two different apps. The accepter now takes the app segment of the
  offer's stream (stamped on the offer as `originStreamId`), and the accept it
  delivers carries the same value; `requesterMeta.appId` is only the fallback
  for an offer from an older requester core, and stays display metadata
  `[CNAC1]`, `[AOAC1]`..`[AOAC3]`, `[HAAC1]`. A grant minted before is
  realigned when the requester's back-channel arrives through it, only when the
  delivered value is the app its own scope stream names `[BCAC1]`, `[BCAC2]`.
  For the consent record this means the app named on the person's side is the
  app whose scope the request used, not a name the requester chose.
  **Correction (open-pryv.io 2.0.0-rc.102, `099ee44e`, `0c49c480`,
  `00514af1`).** Up to 2.0.0-rc.101 the
  server stamped `originStreamId` only when the request sat on a
  `:_cmc:apps:*` stream: a request with a capability written on any other
  stream kept the `originStreamId` its writer put in the content, and the
  requester's core took that value as the invite's scope; and an accept
  through an invite link whose offer had none named the requester's scope
  itself (`requesterOriginStreamId` / `requesterAppCode`), so the accepter
  could anchor the relationship, and the back-channel's permissions, under
  any app scope of the requester's account. From 2.0.0-rc.102 the server
  always sets it (a client value is dropped): from the request's
  `:_cmc:apps:*` stream as before; on any other stream the request is taken
  only from the account's personal token and scoped
  `:_cmc:apps:<requesterMeta.appId>` (an app code: lower-case letters,
  digits and `-`, at most 100 characters, not `chats` or `collectors`, else
  `cmc-capability-request-app-id-invalid`); any other token is refused
  (`cmc-capability-request-app-scope-required`), nothing stored or minted
  `[COSI1]`, `[COSI2]`, `[ZSCM1]`..`[ZSCM4]`, `[ZSCE1]`..`[ZSCE3]`. So
  `requesterMeta.appId` names the scope in that one case. An accept through
  an invite link takes its scope from the offer copy alone (its
  `originStreamId`, else `:_cmc:apps:unknown`, reached only by an offer
  minted before that release on no app stream) `[ZRVS3]`. Both sides of
  such an owner's invite anchor the relationship under the same app scope,
  and the invite can be withdrawn (`consent/invalidate-link-cmc`) from that
  scope.

On a core older than 2.0.0-rc.53, a requester that wants per-member
accesses on a patient account derives them from a delegable grant in
its own backend (workforce Pattern 2 across accounts); since
2.0.0-rc.52 every withdrawal path deletes those derived accesses with
the grant.

## Consequences for compliance claims (consent-related)

- **GDPR Art.7 (Conditions for consent, demonstrability + withdrawability)**
  - Demonstrability: `accesses.get` (with `includeHistory=true`) returns the
    full version chain; the original `consent/request-cmc` event preserves
    what was asked.
  - **User-presence at the moment of consent**: the personal-token gate on
    `consent/accept-cmc` proves the user was signed in when the trigger was
    written, not merely that an app authorized for stream-write performed
    the write. This strengthens the demonstrability claim: the access pair
    + history chain is backed by an auditable user-authentication event.
  - **Two distinct parties, and what the consent covers**: since
    open-pryv.io 2.0.0-rc.38 an account cannot accept its own offer
    (`cmc-self-accept-forbidden`, see "An account cannot consent to itself"
    above), and the accept event records the channels the relationship
    actually got (`features`, resolved from the offer, narrow-only, see
    "Relationship features" above).
  - Withdrawability: `accesses.delete` (full revoke) or `accesses.update`
    (scope-down), both versioned when called through the API route (the
    delete marks the access deleted and keeps it, the update snapshots the
    previous version). For cross-account: `consent/revoke-cmc`
    event triggers the access revocation transactionally on both sides.
    **Record shape of the CMC teardown paths:** since open-pryv.io
    2.0.0-rc.53 every CMC and delegation teardown (a `consent/revoke-cmc`
    revoke by either side, a revocation received from the counterparty,
    an accept rolled back by the CMC handler, a delegation detach, the
    teardown at account deletion, a capability collected, a member
    sweep) is the `accesses.delete` deletion
    (`components/api-server/src/methods/helpers/accessDeletion.ts`):
    the access is marked deleted and listed with `includeDeletions`
    (name kept, never the token), its webhooks are deleted, its alias
    released, the breach-scope index tombstoned, and the accesses it
    manages deleted in the same pass `[GA22]`, `[GA30]`; a re-accept
    mints a fresh access. The URL credentials a relationship access
    kept in `clientData` are removed from its deletion record and
    history rows (`[CMCHS-GUARD]` in
    `components/api-server/test/cmc-handshake.test.js`). Before
    2.0.0-rc.53 these paths
    removed the data grant outright (the access row removed, not
    marked deleted), so the access itself no longer showed the
    withdrawal and no version chain demonstrated it. For withdrawals
    made then the demonstrable record is the `consent/*`
    events: the accept event on the subject's account (with
    `dataGrantAccessId`, and `approvedBy` when a delegate gave the consent)
    and the `consent/request-cmc` event on the requester's account, the
    `consent/revoke-cmc` event where one was written or received, and the
    audit trail (for a detach, the audit row of
    `delegations.detachDelegate`).
    **The withdrawal on the person's own accept event.** Since open-pryv.io
    2.0.0-rc.31 (`b77320df`) a consent ended by a detach carries its end on
    the accept event itself: `content.withdrawal = { at, by:
    'delegation-detach', relId }` `[DCH22]`, `[DDK07]`. Since
    open-pryv.io 2.0.0-rc.36 (`1420fe72`,
    https://github.com/pryv/open-pryv.io/issues/146) every
    other teardown path records it too: the `consent/accept-cmc` event in
    the person's `:_cmc:apps:<app>` scope carries `content.withdrawal = {
    at, by, accessId, revokeEventId? }` (`at` in seconds), with `by:
    'accesses.delete'` when the data grant is deleted through the API
    `[CN58]`, `[DH16]`, `'revoke-cmc'` when the person writes a
    `consent/revoke-cmc` (`revokeEventId` is that trigger) `[CN59]`,
    `[HR32]`, and `'peer-revoke'` when the requester withdraws
    (`revokeEventId` is the revocation's arrival in the person's inbox)
    `[CN60]`. Since open-pryv.io 2.0.0-rc.90 (merged
    on master `42c6bd03`) a relationship is one
    counterparty and one scope stream, and `by: 'replaced'` records a
    consent the person replaced by accepting a second invite of the same
    requester on the same scope: `withdrawal.replacedBy = {
    acceptEventId, accessId }` names the newer accept and its grant; the
    earlier grant and the accesses made through it are deleted once the
    requester's core has taken the new one, and on the requester's
    account the earlier invite reads `revoked` with `replacedBy = {
    inviteEventId }`; no revoke notice is exchanged for it `[CSA05]`,
    `[CSA06]`, `[CSA33]`. The same rule applies to the consents an OAuth
    app-account client collects: two of its `cmcOffers` published on one
    scope stream end each other's grant and sessions on consent, so each
    offer needs its own scope stream; from open-pryv.io 2.0.0-rc.98 the core logs a warning, once per
    client and scope stream, when it happens and `bin/oauth-client.js` reminds the operator at
    registration; nothing is refused `[PMRG18]`, `[OCLI25]`. A retry never restores an older or ended
    consent: the requester's core refuses an accept older than the one
    it holds (`cmc-incoming-accept-superseded`) `[CSA30]`, the person's
    core refuses a queued retry of an accept replaced or ended since
    (`cmc-accept-withdrawn`) `[CSA40]`, `[CSA41]`, `[CSA46]`, and a
    retried accept the requester refuses for good no longer deletes a
    grant it already paired `[CSA47]`. From open-pryv.io 2.0.0-rc.100
    (master `e6636c6a`) the requester's core handles an accept delivered
    through an invite link before it answers (up to 5 s), so a single-use
    link normally reads `consumed` when the person's trigger reads
    `completed` (before, a display lag; a second accepter was refused all
    the same; at most 6 deliveries of one account wait at a time)
    `[CD34]`..`[CD39]`, `[CAA1]`, `[CAA2]`; and a redelivery of an
    accept whose answer was lost, meeting its own consumed link before the
    back-channel arrived, is retried (`cmc-handler-accept-awaiting-pairing`)
    instead of deleting the grant; a grant still unpaired when the retries
    run out is released as before `[CSA48]`. The same
    release reaches a counterparty on the same core in-process on every
    notice path (scope update, revocation at a delegation detach, member
    sweep), so a core that cannot reach its own public URL no longer loses
    those notices `[CN23B]`, `[LDFT1]`, `[LDFT2]`, `[IPAU10]`. The marker sits on the person's side (the one who accepted);
    the requester's record stays its request event and the revocation it
    wrote or received. It is written only once the grant is actually gone,
    never overwritten once set (the first teardown to record it wins), and
    written as an ordinary event update (no history-skipping), so on a
    deployment with `versioning.forceKeepHistory: true` the accept event's
    history keeps the version before it ended (`events.getOne` with
    `includeHistory=true`); without that setting an event update keeps no
    history, and the audit trail is the record of when the consent was
    given. After `accesses.delete` it lands
    shortly after the delete answers, and the person's socket clients are
    notified when it does. Recording it is best-effort: a teardown never
    fails because the marker could not be written, so where a marker is
    missing the events and audit trail above remain the record. A
    `consent/revoke-cmc` whose delete of the relationship access (on the
    person's side, the data grant) fails no longer reads completed: the trigger ends `failed`
    (`cmc-revoke-delete-failed`, naming the accesses still in place) and
    is retried without delivering the revocation again to a peer the
    first attempt reached, and nothing is recorded as withdrawn until the
    delete succeeds `[HR34]`, `[CD26]`. On the receiving side, up to
    open-pryv.io 2.0.0-rc.101 a revocation received from the counterparty
    whose delete of a relationship access failed (a storage error, or the
    accesses could not be read) was only logged, and the counterparty's
    token stayed valid. From
    2.0.0-rc.102 (`099ee44e`, `0c49c480`) the arrival ends `failed` (`cmc-revoke-delete-failed`,
    `failure.detail.failedAccessIds`, `failedPairings`) and the retry loop
    deletes what is left until it is gone, through a further failed read
    or a handler error (`cmc-dispatch-handler-threw`), keeping an access
    that a new accept of the same counterparty paired again meanwhile (that
    relationship is new, not withdrawn), also for a revoke the counterparty
    wrote outside the inbox `[ZKIR1]`..`[ZKIR3]`, `[ZRVM1]`, `[ZRVM2]`,
    `[ZRVS1]`, `[ZRVS2]`. The same release matches a counterparty's user
    name in any case, so a peer whose name holds an upper-case letter is
    found by revocations, chat and system messages `[RKLC1]`. Apps listing a person's consents
    should treat an accept event carrying `withdrawal` as ended: the
    `@pryv/cmc` client's `listAcceptedRelationships` leaves those out by
    default since 3.18.0 (`includeWithdrawn:
    true` lists them), and against a core without the marker an ended
    relationship still looks active there. A consent the
    account holder keeps at detach (`keepAccessIds`, nothing kept by
    default, refused whole with `delegation-invalid-keep-list` when an id
    is not a consent this delegation gave `[DCH23]`) is not withdrawn: its
    grant loses the delegation lineage and its accept event records
    `content.ownerConfirmedAt` `[DCH21]`. `approvedBy`,
    `ownerConfirmedAt` and `withdrawal` are server-owned: no token can
    write, change or erase them through the API `[DCH24]`,
    `[APB08]`..`[APB12]`, `[CN58]`.
    **Server-written fields survive a concurrent client update** (since
    open-pryv.io 2.0.0-rc.38, merge `461f3c4c`). Before, a field the server
    wrote on an event (the withdrawal marker, the owner's confirmation, a
    CMC dispatch status) could be lost when a client updated or trashed the
    same event at that moment, because the client's write was built from the
    copy it had read just before. `events.update`, `events.delete` (trash;
    an event in the shared-secrets namespace is trashed by compare-and-set
    instead, and is never a consent record) and `events.deleteAttachment`
    now apply the client's change onto the
    event as stored at write time: the fields the request changes win, a
    field sent back with the value the request read does not overwrite a
    newer stored value, and `clientData` keys merge onto the stored map
    `[ESR1]`..`[ESR8]`. The built-in PostgreSQL and SQLite stores do this
    read-merge-write atomically (a `SELECT ... FOR UPDATE` row lock on
    PostgreSQL; an immediate transaction on SQLite, whose lock-wait is
    tested `[UEA1]`..`[UEA3]`); a custom data store that does not implement it gets a
    read then an update, which narrows the window without closing it. The
    merge is per top-level field: a client that sends `content` replaces
    the content as a whole, except the server-owned fields below. On every
    CMC event type `content.status` and `content.failure` are now
    server-owned too (an update keeps the stored values and ignores
    client-sent ones), as are the resolved `features` on an accept, and an
    update sending non-object content on a CMC event is refused
    `[APB13]`..`[APB16]`. So a withdrawal stamped while the person's app is
    editing the accept event stays recorded, and a client cannot reset a
    dispatch outcome to make a failed delivery read completed.
    Revoke is access-permission-gated (`AccessLogic.canDeleteAccess`,
    honours `selfRevoke`; from open-pryv.io 2.0.0-rc.97 also an app
    access holding `contribute` or `manage` on the relationship's
    scope), so the relationship's own data-grant access can
    self-revoke without an auth-page bounce, preserving the
    practical withdrawability guarantee while keeping the security
    property (the access being deleted bounds the impact). From
    open-pryv.io 2.0.0-rc.96 a revoke nobody entitled wrote is refused
    at write and never carried out by the retry loop (see the gates
    section above).
  - **Coverage: `implemented`** for cross-account flows; **`implemented`**
    for same-account flows.

- **GDPR Art.30 (Records of processing)**: the access pair + its history
  + the originating `consent/request-cmc` event jointly IS the per-purpose
  processing record. Coverage: `implemented` (where CMC is in use) or
  `facilitated` (where implementer must carry consent text in clientData
  themselves).

- **GDPR Art.7(3) (Right to withdraw)**: `implemented` via
  `accesses.delete` + (cross-account) `consent/revoke-cmc`; CMC bidirectionality
  ensures the counterparty is notified. Since open-pryv.io
  2.0.0-rc.36 (`1420fe72`), the person's own accept
  event records each withdrawal, whichever party and path ended it
  (`content.withdrawal`, see the Art.7 withdrawability paragraph above)
  `[CN58]`, `[CN59]`, `[CN60]`, and a revoke whose local delete failed is
  retried instead of reading completed `[HR34]`.

  **Shipped in `open-pryv.io` 2.0.0-rc.20** (deployed 2026-09-16 to all three
  cores; client helpers in `@pryv/cmc` 3.13.0). Verified live on a deployed core:
  the withdrawing party's own grant answers 200 before the revocation and 403
  after it.

  **Scope of the enforcement, verified 2026-09-15.** A relationship is carried by
  two accesses, one on each account, each holding the other party's token. Both
  are now destroyed on a withdrawal, each by the server that hosts it: the
  withdrawing side deletes the access the peer was using against it, and the
  receiving side deletes the access the revoke arrived through when the
  `consent/revoke-cmc` lands (`handleIncomingRevoke`). Until that receiving-side
  teardown shipped, only the local half was enforced, so a party that withdrew
  kept a working token on the counterparty's account until their own app deleted
  it; the documentation instructed integrators to do so. The subject-withdrawal
  direction (the data subject withdraws, the requester loses read) was enforced
  throughout, since that is the local half on the subject's own account.

  **Delivery of the notification** (open-pryv.io 2.0.0-rc.53,
  https://github.com/pryv/open-pryv.io/issues/157). A revoke notice the
  counterparty could not take after the in-request attempts (network error,
  timeout, 5xx) is queued, endpoint and body, in the account's hidden retry
  stream and re-sent by the retry loop after 1, 5 and 25 minutes, about 2
  hours, then every 6 hours: eight re-sends over about 27 hours, then marked
  `failed-permanent` for the operator (the record keeps the host, never the
  token); the trigger reports `content.deliveryQueued: true` `[HR25]`,
  `[DH25]`, `[RQ20]`..`[RQ23]`. A raw `accesses.delete` of a relationship
  access and a delegation detach queue their notices the same way. A 4xx is
  the peer's answer and is not retried `[RQ24]`. A notice that lands after the
  parties re-established the relationship under the same scope tears nothing
  down: it names the accept it ends (`content.acceptEventId`, `revokedAt`) and
  is marked `content.superseded` on arrival `[CIR26]`, `[CIR27]`.
  Residual: the notices sent while an account is being deleted are not queued
  (no account is left to hold them), and nothing is queued while
  `cmc.retryLoop.enabled` is `false` `[HR26]`, `[DH26]`, nor, since
  open-pryv.io 2.0.0-rc.56, a notice to a destination the outbound guard
  refuses (marked failed at once, `[HR41]`, `[RQ33]`; see "Calls to a
  counterparty" above). A notice that never
  reaches the peer means the peer never runs its teardown, so the withdrawing
  party's access on that account outlives the relationship until it expires or
  is deleted there. The withdrawal is complete and effective on the withdrawing
  account regardless, which is where the subject's data lives in the
  subject-withdrawal case.

- **HIPAA-Privacy §164.508 (Authorizations)**: same primitive maps;
  authorization is an access with the appropriate scope; revocation is
  symmetric.

- **GDPR Art.26 (Joint controllers), does NOT apply to CMC by
  default** (Q18 finding, 2026-05-20). CMC requires subject
  validation: User A's `consent/accept-cmc` event is what
  authorises any cross-account flow to User B's operator. Each
  operator remains the SOLE controller for their respective
  user's data; the lawful basis for B's operator processing A's
  data is A's CMC consent record (Art.6(1)(a)), not a
  controller-to-controller agreement. This is controller-to-
  controller transmission *via subject consent* (Art.20(2)
  lineage). Real Art.26 only fires when two operators decide on
  joint processing independently of subject choices, outside
  the CMC primitive.

## Distinction the matrix must surface

- **Primary record**: the access (permissions, clientData, version chain).
- **Negotiation audit**: the `consent/*` events on the requester + accepter
  accounts.
- **Implementer requirement**: when using CMC, the implementer's app is
  responsible for writing the `consent/request-cmc` event with the full
  consent text in `.request.consent`. When NOT using CMC, the implementer
  must carry the consent text in `clientData` themselves (or in a custom
  event-type), the matrix's `documented` / `facilitated` distinction
  depends on which path they take.

## Code references (current master)

- `components/cmc/README.md`: canonical design document. CMC plugin is on
  master in `2.0.0-pre.3`.
- `components/cmc/IMPLEMENTERS-GUIDE.md`: customer-facing wire shape.
- `components/cmc/INTERNALS.md`: plugin-side flow diagrams.
- `components/cmc/src/accessesUpdateHook.ts`: post-hook that fires when
  `accesses.update` runs (links scope changes to outbound notification).
- `components/cmc/src/features.ts`: resolution of a relationship's
  `features` from the offer (narrow-only); `hooks.ts`
  `createCounterpartyFeatureGateHook`: the inbound chat / system-messaging
  guard.
- `components/cmc/src/acceptServerOwnedFieldsHook.ts`: server-owned content
  fields (`approvedBy`, `ownerConfirmedAt`, `withdrawal`, the resolved
  `features` on an accept; `status`, `failure` on every CMC type);
  `components/api-server/src/methods/events.ts` `mergeOntoStored`: the
  write-time merge of a client update onto the stored event.
- `components/cmc/src/handleMemberAccess.ts`, `memberAccessHooks.ts`,
  `memberMintRegistry.ts`, `memberLedger.ts` (the member access mint and
  its ledger), `memberSweep.ts`, `handleMemberRevoke.ts` (offboarding),
  `retryQueue.ts`, `bootRetryLoop.ts` (the retry loop: trigger retries,
  revoke-notice re-sends, the periodic ledger pass).
- `components/cmc/src/constants.ts` `canonicalLocalStreamId` and
  `components/mall/src/helpers/storeDataUtils.ts` `canonicalStreamId` (the
  canonical spelling every guard compares, 2.0.0-rc.56);
  `components/business/src/outbound/peerFetch.ts` (the counterparty
  destination guard, 2.0.0-rc.56).
- `data-types/src/consent.json`: the 10 `consent/*` formats (catalogue
  1.3.0).
- `data-types/dist/event-types.json`: built artefact consumed at runtime
  via `service.eventTypes` config.

## Reviewer follow-ups

- Find + cite CMC test codes (`components/cmc/test/`).
- Verify CMC plugin loading mechanism: is it shipped enabled by default in
  `2.0.0-pre.3`, or is operator-opt-in required?
- Confirm `clientData` convention for non-CMC consent capture, is there a
  documented schema, or is it implementer-defined?
