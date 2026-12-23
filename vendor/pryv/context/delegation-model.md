# Account delegation: owner-equivalent control with an authoritative, genuine-login-gated teardown

Pryv lets one account be controlled by one or more **delegate accounts**. A
delegate holds an **owner-equivalent personal token** over the controlled
account — it can do everything the account owner can do through the standard
API — with a single, deliberate exception: **a delegate can never remove a
delegation**, not its own and not a co-delegate's. Removing a delegation
(detach) requires a **genuine interactive login on the controlled account
itself**. This note describes the model the matrix rows cite; the
implementation is the `delegation` plugin at
`open-pryv.io/components/delegation/` (shipped on the account-delegation
feature line; skeleton `46ae0c23`, handshake `1a797815`, delegate token +
audit/accessInfo `6f220187`, authoritative detach `6c618f24`, create-from-
delegate `42c4b7d8`, internal-read hardening + same-core audit parity
`e75f2155`, wildcard-read exclusion `00edf2a1`).

## What it is (and is not)

- **A plugin, not a storage engine.** Delegation owns a reserved stream-id
  namespace (`:_delegation:*`) and a set of guard write-hooks. All delegation
  state lives in the controlled account's own standard per-user storage; there
  is no new engine and no central registry.
- **Owner-equivalent, minus detach.** The delegate token is a personal-class
  token minted on the controlled account and backed by a session, exactly like
  a normal login token. It carries full owner authority over that account's
  data. The one power it lacks is dissolving the delegation relationship.
- **The controlled account stays the identity.** For a delegate token,
  `accessInfo` reports the controlled account as `user.username` (the token
  acts AS the account); an additive `delegation` field names the relationship
  (see below). The delegate does not impersonate a different username — it
  operates the controlled account under its own attributable token.

## The two roles

Each account can play either or both roles:

- **Controlled account** — the subject whose data is delegated. It holds the
  **authoritative** relationship records, mints the delegate tokens, and is the
  only party whose genuine login can tear a delegation down. It also
  **initiates** the attach handshake (it invites a delegate).
- **Delegate account** — the party granted control. It accepts or refuses an
  invite, then holds and uses the owner-equivalent token. Its local record of
  the relationship is an **advisory mirror**: it grants nothing on its own and
  can be dismissed locally, but dismissing it does not end the delegation
  (only a genuine login on the controlled account does).

## The genuine-login detach gate (the security crux)

Detach may only be driven by a **clean interactive login on the controlled
account**: a `type: 'personal'` access carrying **no** forge-protected
`clientData.delegation` marker. A delegate token is *also* `type: 'personal'`,
so the token type alone discriminates nothing — it is the **absence** of the
delegation marker that proves the token came from the account's own login flow
rather than from a delegate. The marker is forge-protected on create *and*
update for every token class (the plugin's forge hooks), so a marker-free
personal token provably originated from a genuine login and cannot be
fabricated by a delegate. A control access (`type: 'shared'`) is rejected by
the type check outright.

The consequence is the property the compliance rows lean on: **control of the
account can always be reclaimed by whoever can genuinely log in to it**, and no
delegate — however privileged — can lock the owner out or silently shed
oversight by removing a co-delegate.

## One level only: no chains of delegates (open-pryv.io 2.0.0-rc.98)

Up to 2.0.0-rc.97 a delegate token,
used on the account it manages, could ask a delegate token for the accounts
that account itself manages, accept a delegation invite for it, or create a
controlled account for it: the delegate of a delegate then held an
owner-equivalent token of the first account, which its owner never chose and
whose records did not name it. From 2.0.0-rc.98 these three calls answer
`403 delegation-chain-not-allowed` to a delegate token, also inside a batch
call; they need a sign-in of the account itself `[DCN1]`, `[DCN3]`, `[DCN4]`,
`[DCN5]`, across cores too `[DCN6]`; one level works as before `[DCN2]`. Every
client-facing delegation method is classified when the server starts, and an
unclassified one stops the start `[DCN7]`. On a multi-core platform the rule
holds once every core runs that release.

- **Tokens obtained through a chain before the upgrade.** Such a token is the
  delegate token of the account in the middle on the first account, shared by
  every client of that delegate; ordinary use keeps its session alive, so it
  does not expire on its own. The first account's owner ends it by detaching
  that delegate and inviting it again (or the delegate signs out with that
  token and asks a new one).
- **Residual.** A delegate has owner-equivalent control of the account it
  manages, so an act that gives it a sign-in of that account (setting its
  password) lets it sign in as that account and act as its delegate. The rule
  removes the silent path, not that one.
- **The credentials delegation keeps are not listed.** From the same release
  the accesses the plugin keeps for a delegation (control and notify channels,
  a pending invite's capability, the delegate token) are returned by
  `accesses.get` / `accesses.getOne`, history included, without `token` and
  `apiEndpoint` to every caller but the access itself; `clientData.delegation`
  still identifies them `[DNT1]`..`[DNT5]`. Before, a delegate could read the
  notify credential and remove its own record of a delegation while its token
  kept working, and the controlled account could read its delegate's token.
- **The owner's webhooks** (open-pryv.io 2.0.0-rc.100, master `5908be7f`). A delegate token reads every webhook of the
  account, with the URL reduced to scheme, host and path on those it did not
  create (already so); from that release it may also update, delete or test
  only the webhooks it created (those of the accesses it created), as for
  `webhooks.rotateSecret`: before, it could point an owner's webhook at a
  receiver of its own choice `[ADCR12]`, `[DPRN3]`.
- **Reserved app ids.** A delegate token is the session of the app id
  `delegation:<delegate>@<host>` on the account it manages; sign-in and
  registration refuse an app id starting with `delegation:` (any case), so the
  controlled account cannot be answered its delegate's live token `[DRAP1]`,
  `[DRAP2]`, `[DGC07]`.
- **The marker with delegation off.** `clientData.delegation` written by a
  client is refused whatever `delegation.active` says (before, with delegation
  off, it was accepted and would have been trusted once delegation was turned
  on) `[DFRG1]`..`[DFRG3]`.

## Bounded invites and controlled-account creation (open-pryv.io 2.0.0-rc.99)

Any account can send any other a
delegation invite, and creating a controlled account is a way to register an
account. Up to 2.0.0-rc.98 neither was bounded:

- **Pending invites could hide active relationships.** An account's
  delegation records were read newest first, up to 1000. An account that
  received more than 1000 invites (any account can send them) lost its older
  relationships from `getToken`, `acceptAttach`, `refuseAttach`,
  `listControlled` and from the checks made when it is deleted (the
  "controlled accounts without email" guard). From 2.0.0-rc.99 records are
  read by status and by relationship id: an active relationship is always
  found, whatever the number of pending invites. A list cut at 20 000
  records of one status answers `truncated: true`, and the deletion guard
  holds the deletion (fails closed) when it cannot read them all.
- **Pending invites are bounded per account.** At most
  `delegation.maxPendingInvitesReceived` invites received (default 50) and
  `delegation.maxPendingInvitesSent` sent (default 20; both at most 500);
  past either, `requestAttach` answers `429
  delegation-too-many-pending-invites` with the side that is full
  (`received`: the delegate answers some; `sent`: the account cancels
  some). Until then every refusal by the delegate's core was answered `503`.
  An account
  already holding 1000 or more pending invites (written before the release)
  is refused every new invite the same way, whatever the configured limit,
  until enough of them have expired and been deleted. Known disclosure:
  `side: received` tells the requesting account that the named account is
  at its limit.
- **Invites expire.** An invite not answered within 30 days is left out of
  both lists, no longer blocks a new invite to the same delegate, and its
  accept answers `410 delegation-invite-expired` and deletes it. Expired
  invites are deleted, at most 200 per write and with no periodic job, on
  the requesting account by its next invite request, and on the delegate's
  account by the next invite it receives, accepts or refuses; cancelling an
  invite and the lists delete none. Invites made by earlier releases follow
  the same rule from the day they were made.
- **A refusal applies to a pending invite only.** `refuseAttach` used to
  delete the delegate's record whatever its status: a delegate could drop
  its record of an active relationship, leaving the controlled account with
  an active delegate and a control access nobody could use (the "delegate
  walks away from a password-less dependant" case the deletion guard is
  there for). From 2.0.0-rc.99 it answers `404 delegation-not-found` on an
  active or stale relationship; an active relationship ends by the
  controlled account's genuine-login detach, as before.
- **Creating a controlled account follows the registration policy** of the
  core that creates it: where registration needs an invitation token, so
  does `createAccount` (`400 invitationToken-invalid` without a valid one; a
  stored token is consumed, and given back when the creation fails), and it
  is closed while the platform setup is pending (`403 forbidden`), as
  registration is, checked by the core the request reaches and again by the
  core that creates the account, whatever asked it. The operator may opt out
  (`delegation.accountCreation.followRegistrationPolicy: false`). One account
  creates at most `delegation.accountCreation.maxPerDay` accounts a day
  (default 20, `429 delegation-too-many-accounts-created` with
  `Retry-After`); a failed creation does not count, except one refused for
  a wrong token or for an email held by another account, which bounds token
  guessing and address probing through this path. An email held by another
  account is answered `409 item-already-exists` with the field, as
  registration answers it (it was answered as a taken username).
- **An account created on another core that the delegate could not record is
  removed** (open-pryv.io 2.0.0-rc.103).
  Up to 2.0.0-rc.102, when the new account was on another core and the
  delegate's record of it could not be written, the account stayed there with
  its relationship. The delegate's core now asks the account's core to erase it
  through a core-to-core route, `POST /<username>/delegations/controlled-side/undo-creation`
  (`delegations.undoCreation`), reachable only with the control access the
  creation minted (no admin key, no peer signature: the credential is the one
  that account's creation handed to the delegate's core). The account's core
  refuses unless the account is exactly what the creation left: its
  relationship active and made by that creation with that control access, the
  account's only one, at most 10 minutes old, no delegate token taken, no other
  access ever, password and proved addresses unchanged `[DUCB1]` to `[DUCB4]`,
  `[DUCC1]` to `[DUCC7]`. It checks again once the erasure is recorded, so a
  token taken in between stops it. Every refusal answers the same `403
  forbidden`, whatever the reason, and is logged as a warning on the account's
  core (relationship id, account name, refusal id), so a caller cannot probe
  the account's state. The account is erased as a failed creation is rolled
  back: the name is free again and the invitation token is given back, only
  once the erasure has started (an erasure that cannot start leaves the token
  consumed `[DUCR1]`). An account that could not be removed stays with its
  relationship and keeps its count against the daily limit above, where a
  failed creation otherwise does not count `[DCMW6]`, `[DUCX1]` to `[DUCX4]`.
  The call is in the audit method registry and is recorded without an account
  (the account it undoes is gone when it is recorded). Residual: such an
  erasure writes no erasure-ledger record, as the rollback of a failed
  creation writes none (very low: the account held no data a subject could
  have put there).
- **Configuration is checked.** The limits take a positive integer (a
  decimal string too); 0 or below means the default; any other value stops
  the delegation methods from starting, so a typo never silently becomes a
  default.
- **Residual: the address is not proved where the platform does not
  require it** (`emailStatus: asserted`): the email given to `createAccount`
  is then stored as given, as a registration stores it; an account without
  email is the feature (a dependant), and the delegate is named on the new
  account's records. Elsewhere see "The email of a created account" below.

## Handshake, create-from-delegate, cross-core

- **Controlled-account-initiated attach.** The controlled account requests
  attachment to a delegate; the delegate accepts or refuses. The only
  no-prior-credential delivery is the initial invite (an operator-admin-key-
  gated system endpoint); every later step rides a plugin-minted, forge-
  protected marker access used as a one-method bearer credential, so the
  blanket write-guard over `:_delegation:*` is never opened.
- **Create-from-delegate.** A delegate can provision a brand-new controlled
  account and attach to it in one flow, optionally seeding it with an
  email/password so the subject can later log in genuinely (and thus retain the
  power to detach). Useful for a guardian setting up an account on a
  dependant's behalf.
- **The email of a created account** (open-pryv.io 2.0.0-rc.99). Where registration
  requires a proved address
  (`account.emailVerification.requireAtRegistration: true`), the core that
  creates the account no longer stores the given address as its email without
  a proof, whatever `delegation.accountCreation.followRegistrationPolicy`
  `[DCEP11]`, `[DCEP12]`. With `emailProof` (the proof of
  `POST {register}email-challenge/verify`) the address is the account's email,
  proved `[DCEP6]`; an invalid proof answers `403` and creates nothing
  `[DCEP7]`. Without it the account has no email: the address is pending,
  reserves nothing, and a verification mail goes to it once the creation is
  complete, when the verification mail is on `[DCEP3]`, `[DCEP4]`, `[DCEP9]`,
  `[DCEP15]`, at most one per address per resend cooldown whatever the account
  `[DCEP16]`. The answer says what became of it: `emailStatus` (`proved`,
  `pending`, or `asserted` where the platform asks no proof) and
  `emailVerificationSent`. The first address proved on an account without a
  primary email becomes it, with no signed-in call `[DCEV1]`..`[DCEV4]`, so the
  password reset then reaches its holder `[DCEP5]`. An address still pending is
  not an email for the deletion guard below: a delegate whose controlled account
  has only a pending address is held, as with none `[DCEP13]`. `email`,
  `emailProof` and `language` are type- and length-checked on both entries
  `[DCEP14]`. Before, the address was stored and reserved unproved. A core of an
  earlier release still does so during an upgrade.
- **How a relationship was made, shown in the listings.** From
  open-pryv.io 2.0.0-rc.93, each item of `delegations.listDelegates` (the controlled
  account's view of its delegates) and of `delegations.listControlled` (the
  accounts a delegate manages) carries a read-only `origin`: `created` when
  the delegate created the account (create-from-delegate), `attached` when
  the account invited an existing delegate, whatever the status (`invite`,
  `active`, `stale`). The core sets it when the relationship is made; an
  `origin` sent by a client is ignored, and no client can write a
  delegation record `[DLOR1]`, `[DLOR2]`, `[DLOI1]`, `[DLOI2]`, `[DLOI4]`
  (through `events.update` only from 2.0.0-rc.102, see "Namespace guard
  posture").
  Relationships made before that release carry no stored value: the
  listings answer the value of the rule `requestedAt === activatedAt`
  (`created`), else `attached`, computed at read time with no record
  rewritten, and an invite made before the release gets `attached` stored
  when it is accepted `[DLOR3]`, `[DLOR4]`, `[DLOI3]`. For those older
  relationships the value is derived from their timestamps, not recorded
  when they were made.
- **Cross-core, same platform.** Both roles work when the two accounts live on
  different cores of the same platform, as well as same-core. Control endpoints
  stay server-side; the delegate retrieves its token through a wrapper rather
  than holding a cross-core control endpoint directly.

  ⚑ **Accuracy note (2026-09-16).** The cross-core half of this statement was
  aspirational for the 2.0.0-rc.19 and rc.20 releases: resolving the peer
  account's core read a field that is written only when an operator configures
  an explicit core URL, which the installation wizard and the bootstrap bundle
  do not do. On a platform relying on DNS-derived core URLs, every cross-core
  delegation call was refused, so only the same-core half of the capability was
  actually reachable there. Resolution was corrected to use the platform's own
  core-URL helper (derivation included); the statement above describes the
  corrected behaviour and holds for releases carrying that fix. Compliance rows
  citing delegation are unaffected in substance, since none of them depends on
  the accounts living on different cores, but a reader auditing a deployment
  running rc.20 or earlier should expect same-core only.

## Bound to the delegate account, not its name (open-pryv.io 2.0.0-rc.107)

Since open-pryv.io 2.0.0-rc.47 the deletion of a delegate account sends the
end of each of its relationships to the controlled account (on the same core
directly, on another core through `POST /<username>/delegations/controlled-side/release`),
which removes the delegate token, the control access and what the delegate
granted there `[DADL02]`. Up to 2.0.0-rc.106 two gaps remained:

- **The release was sent once.** When the controlled account's core could
  not be reached during the deletion, the relationship stayed `active` there
  with a working delegate token whose holder no longer had an account.
- **A delegate on another core was checked by its name only.** A name freed
  by the deletion and registered again by another account passed the check
  made at each token issue.

From 2.0.0-rc.107:

- **The delegate account is checked, not its name.** At every delegate
  token issue, after the controlled account lists its delegates (at most 10
  relationships a call, each at most once a day, an undecided one at most
  once an hour) and by the operator tool below, the controlled account's
  core asks the delegate's core whether the account behind the name still
  holds the relationship. The question is authenticated by the
  relationship's own notify credential, which only the account the
  relationship was opened with holds and which is erased with it (new
  core-to-core call `POST /<username>/delegations/delegate-side/status`,
  method `delegations.getRelationshipStatus`, any other token `403`,
  refused on a suspended account); on the same core the delegate's record
  is read directly. A refused credential, a record that no longer holds the
  relationship (outside the first 10 minutes after its activation) or
  another account id reads "gone" `[DVER01]`..`[DVER09]`, `[DVF01]`..`[DVF06]`,
  `[DV2C1]`..`[DV2C4]`. An answer that settles nothing (unreachable, an
  earlier release, a malformed answer) changes nothing: the token is
  issued as before `[DVI01]`..`[DVI03]`.
- **"Gone" retires the delegate's credentials on the controlled account.**
  The relationship turns `stale`; the delegate token and its session, the
  control access and the accesses the delegate granted are removed; the
  consent grants it gave and the `stale` relationship stay for the
  account holder, who reviews them at detach (`keepAccessIds`)
  `[DRET1]`..`[DRET5]`, `[DCRC6]`, `[DCRC7]`. Before, a `stale` relationship
  kept them until the holder's detach. A retired control credential answers
  `403 invalid-access-token` on `controlled-side/*`.
- **Both sides read the end the same way, and only from an ended
  relationship.** A relationship the delegate's record shows `stale`, or no
  longer holds, is ended on the controlled side too. The delegate's record
  turns `stale` only when the controlled account's core refuses the control
  credential or answers `410 delegation-not-active`; any other refusal (the
  controlled account suspended, a mismatch, a forbidden call) answers `503`
  and changes nothing `[DGTS2]`, `[DV2C5]`, `[DVF08]`. A delegate that
  changed its username is matched by its account id and keeps its
  relationships on the same core `[DPGN4]`, `[DVF07]`.
- **Teardown deliveries of a deleted account are retried.** The release of a
  deleted delegate, the refusal of its pending invites and the detach notice
  of a deleted controlled account that do not get through (unreachable,
  timeout, 5xx, 408, 429) go to the core's deletion outbox and are re-sent
  for 30 hours, like the consent revocations of a deleted account, when the
  retry loop is on (`cmc.retryLoop.enabled`, default) `[DRO01]`..`[DRO05]`.
- **Operator tool.** `bin/admin.js delegation audit-delegates [--username
  <name>] [--apply] [--offline] [--json]` lists the active relationships of
  a core's accounts with the verdict on each delegate (`ok`, `gone`,
  `unknown`); report only by default; `--apply` retires the gone ones,
  records the delegate's account id where it lacked one (relationships made
  before 2.0.0-rc.47), and tells the running core; each run is recorded in
  the platform trail (`admin.cli.delegation.delegatesAudited`)
  `[DAUD1]`..`[DAUD3]`. Upgrade step: once every core runs the release,
  run the report on each core, then `--apply`.
- **Cross-account consent (CMC) keeps its own identity.** A name registered
  again reaches nothing of an old consent relationship: its credentials
  belong to the erased account and are refused `[CRN01]`, `[CRN02]`.

What stays open (residuals):

- A delegate token a client saved and keeps using, after a release that
  never got through within 30 hours, stays valid until the next check
  (a token request, the holder's list, the operator tool); there is no
  check at each use of the token.
- An undecided answer keeps the name check: a delegate's core that is
  unreachable or not upgraded gives no better check than its name.
- A core that refuses every relationship credential (its token protection
  key lost, or restored from a backup older than its relationships) is read
  by the other cores as "the delegate no longer holds it": they retire the
  relationships whose delegate lives there, which cannot be undone. After
  such a restore, run the tool's report on the other cores before their
  accounts reach the restored core.
- A relationship made before the delegate's account id was recorded
  (before 2.0.0-rc.47), whose delegate later changed its username, answers
  `503` to the delegate's token request on the same core until a passing
  check (the holder's list, a token issue through the control channel, the
  tool's `--apply`) records the id; nothing turns `stale` meanwhile.
- The cancel of a pending invite sent by a deleted controlled account is
  not retried (the invite expires); consent grants given by a vanished
  delegate wait for the holder's review.

## Namespace guard posture (`:_delegation:*`)

The whole `:_delegation:*` namespace is plugin-owned end-to-end. Unlike the
cross-account messaging namespace it has **no** user-creatable region: user
code may neither create, delete, nor write anywhere under it via the generic
routes, and no `delegation/*`-typed event may be written by any token
(capability tokens included). The plugin-internal subtree
(`:_delegation:_internal:*`) is additionally **read**-guarded on
`events.get` / `events.getOne` / `streams.get` (all query forms: bare string,
`{streamId}`, and logical `{any|all|not}`), because its mirror events carry a
control-channel bearer that must never reach a client; and a wildcard `*`
event read excludes the hidden plugin-internal namespaces so a broad read
cannot exfiltrate them either. From open-pryv.io 2.0.0-rc.110 the subtree is a hidden
region, declared in one table with the cross-account messaging one
(`open-pryv.io/components/business/src/streams/hiddenRegions.ts`): no read path
returns it to any access, the personal one included, whether the plugin is
active or not (`events.get` in every query form, `events.getOne`,
`streams.get`, attachments, previews, series, deletion records that keep their
streams, change notifications); a permission on it is refused at access
creation, update and `accesses.checkApp` (`delegation-protected-stream-grant`),
for every access, and in cross-account consent offers and scope changes; and
no API write reaches it, whether the plugin is active or not (stream create,
update and delete answered as for a missing stream, `delegation-reserved-stream`
unchanged while the plugin is active; event writes refused with
`delegation-reserved-stream` before any existence check). Tests `[HDN3]`..`[HDNF]`,
`[HDNJ]`, `[HDNO]`, `[HDNK]`, `[HDNP]`, `[HDNA]`, `[PVX3]`, `[HFX3]`, `[VC11]`.
"No `delegation/*`-typed event may be written by any token" then holds for the
internal subtree whatever `delegation:active`. Up to 2.0.0-rc.109 a personal
token could rename these streams and, with the plugin off, read their events by
id, delete them or write events there. From open-pryv.io 2.0.0-rc.92
`events.update`,
`events.delete` and `events.deleteAttachment` on an internal event answer
`404 unknown-resource` for every access, personal included, as
`events.getOne` does (they answered `400 delegation-managed-resource`); an
event on the namespace root keeps `delegation-managed-resource`.

Up to open-pryv.io 2.0.0-rc.101 the `events.update` guard judged the stored
event only: an update could move an event into a `:_delegation:*` stream (the
`:local:` form included) or give it a `delegation/*` type, whatever the token,
the personal one included. "No `delegation/*`-typed event may be written by
any token" held for `events.create` only, and any token able to update an
event of the account (an app token with `manage` on `*` included) could write
a record the plugin then read as one of its own. From open-pryv.io
2.0.0-rc.102 (commits `1639bcf2`, `07e62c93`) the updated event is judged too: `400 invalid-operation`,
`delegation-reserved-stream`, as on `events.create` `[DEU04]`..`[DEU06]`,
`[DUPG1]`..`[DUPG3]`. Records written that way before stay in place, and the
API can neither change nor delete them. The plugin writes its records as
`system`, so the open-pryv.io changelog lists the others by their author (one
query for PostgreSQL, one for SQLite); a record with no author predates the
author stamps and was written by the server. A listed mirror names the core
its account would ask for a delegate token: review it with the account owner
before removing it.

Since open-pryv.io 2.0.0-rc.56 these guards judge the stream an id resolves
to, whatever spelling a request uses: the store-prefixed form (`:local:<id>`,
which addresses the same stream as `<id>`) is canonicalised before any check.
The same release also refuses, for every token (the owner's included), a
`streams.create` or a move (`streams.update` with a new `parentId`) whose
parent is inside `:_delegation:*` (`delegation-reserved-stream`), a move of a
`:_delegation:*` stream out of its place, and trashing one `[CNRP6]`,
`[DSC05]`, `[DSU01]`, `[DSU02]`. Before rc.56 a store-prefixed spelling was not
recognised by the guards and the parent of a new or moved stream was not
checked, so "no user create" held only for requests naming a
`:_delegation:*` id directly in its canonical form.

## Credentials the records keep, sealed at rest

The plugin's records hold three credentials: on the controlled account's
record, the notify endpoint (a token on the delegate's account, used for the
teardown notice); on the delegate's record, the control endpoint (a token on
the controlled account: whoever holds it can mint delegate tokens for that
account) and, during an invite, the invite capability URL (removed at
accept). No API result returns them; the read guards above keep the records
themselves from clients.

From open-pryv.io 2.0.0-rc.94 the three are also stored sealed in the record, under the
access-token key (`auth.accessTokensKey`, else the key root: `auth.keyRoot` from
open-pryv.io 2.0.0-rc.108, else
`auth.adminAccessKey`), bound to
the account, the record and the field: a value copied to another record, field
or account does not open. A record of an earlier release is sealed at its
first read; `node bin/access-tokens.js seal-records`, run once after the
upgrade (the core may be running), seals the others, and `status` reports
`delegationRecords`. `rekey` re-seals them; `unprotect --yes` writes them back
in clear before a rollback (a record it cannot process is listed, exit code 2).
A value that no longer opens (tampered, or under a key not re-keyed) reads
absent: that delegation is unusable until it is made again (detach and attach,
or cancel and invite again); nothing fails at start. A backup carries the
records sealed: they open when restored on the same core or one with the same
key under the same account id; a restore that remaps the account id leaves
them unreadable, and one under another key needs `rekey --previous-key-file`
with the source core's key. Still in clear: on a core with
`versioning.forceKeepHistory`, the history versions written before the
upgrade (`status`: `historyClear`, not rewritten), and the deletion records of
delegation records deleted before the upgrade and kept whole by
`versioning.deletionMode: keep-everything` (the tokens behind them were
revoked at the detach). Rows: `iso-27001.A.8.5`, `iso-27001.A.8.24`,
`hipaa-security.164.312(a)(2)(iv)`, `hipaa-security.164.312(d)`.

## Per-delegate audit attribution

Every delegate's actions are attributable on the **controlled account**: the
audit trail stamps `content.delegation` and records each delegate's activity
under its own delegate-token access stream, so an auditor reading the
controlled account's log can tell which delegate did what. This holds for
**same-core** and **cross-core** delegation alike (same-core issuance writes
the same `delegations.issueToken` audit record the cross-core path does, so
single-core deployments keep an equivalent per-issuance trail). The full
`delegations.*` method family (attach / accept / refuse / cancel / detach /
dismiss / createAccount / issueToken / list) is in the audit method registry.

## The `accessInfo.delegation` field

`accessInfo` (`GET /access-info`) surfaces an additive, first-class
`delegation` object derived from the forge-protected `clientData.delegation`
marker, so a client need not parse `clientData`:

- for a **delegate token**: `{ isDelegatedAccess: true, controlledUsername,
  delegate }` — the caller learns it is operating a controlled account and
  which delegate identity it is acting as;
- for a **control** access: `{ kind: 'control', controlledUsername, delegate }`;
- for an access **granted through a delegation** (see the next section):
  `{ isDelegatedAccess: true, controlledUsername, delegate, grantedVia: 'app' }`.

The field is additive only; existing `accessInfo` consumers are unaffected.

## Accesses granted through a delegation (`delegated-child`)

A delegate may grant a third-party app access to the controlled account, the
way the account holder grants one. The platform's authentication page does it:
after the delegate signs in, it asks whom the access is for, obtains a
delegate token for the chosen controlled account (kept in the page's memory
only, never stored and never handed to the app), and creates an ordinary `app`
access on the controlled account with the permissions the app requested. The
app receives that access only; the owner-equivalent delegate token never
leaves the page. An app can opt out per request (`actAs: 'deny'` on the auth
request). Shipped on open-pryv.io master in `91b06363`, `ef0a3f75`,
`5943ca0b`, released in 2.0.0-rc.23 (2.0.0-rc.22 and earlier do not
carry it).

An app can also require the opposite, since open-pryv.io 2.0.0-rc.36
(`1420fe72`,
https://github.com/pryv/open-pryv.io/issues/148): `actAsManagedOnly: true`,
with `actAs: 'allow'` or a username, asks that the access be granted only for
an account the user manages (refused with `400 invalid-parameters` with
`actAs: 'deny'`, without `actAs`, or when not a boolean). The core stores it
and echoes it on the 201 and the NEED_SIGNIN poll, and the outcome post cannot
add or clear it, but the core does not enforce it: the authentication page
does, and an older page behaves per `actAs` `[RAM01]`, `[RAM02]`, `[RAM03]`.

**The lineage attribute.** Every access created through `accesses.create`
while the caller is authenticated by a delegate token, or by an access itself
granted that way, carries a server-stamped attribute
`clientData.delegation = { kind: 'delegated-child', relId, delegate,
viaAccessId }`:

- `relId` names the delegation relationship, `delegate` the delegate
  identity (`username`, and `hostSlug` when known), `viaAccessId` the access
  that created it (the delegate token, or the parent app access for an access
  an app created in turn), so the chain back to the delegation is recorded on
  the access itself.
- It is stamped from the authenticated access only, never from the request:
  a client-supplied `clientData.delegation` is still refused on create and on
  update for every token class, so the attribute cannot be forged, changed or
  removed by any client. An update that replaces or clears `clientData` keeps
  it. `[DLN01-04]`, `[DCH01]`, `[DCH03]`, `[DCH04]`, `[DCH06]`, `[DCH07]`,
  `[DUP01-04]`.
- `accessInfo` reports it (`grantedVia: 'app'`, above) `[DCH02]`, and every
  audit record of an action taken with such an access carries the delegate in
  `content.delegation`, as for the delegate token itself `[DCH05]`.

**Consent is recorded on the subject's account.** The access, which is the
consent record in Pryv (see `context/cmc-consent-primitives.md`), lives on the
controlled account: the account of the data subject, not the delegate's. It is
versioned and revocable like any access, and the subject (for example a young
person who has taken over their account) sees it among their apps. The grant
itself is audited on the controlled account under the delegate token that
created it. When the auth request carries a consent form, the server checks
the delegated grant against the offer exactly as for the holder's own grant
`[DCH13]`. The `delegation` block an auth page posts with the accepted request
is a display hint for the app; `accessInfo` is the authoritative answer.

**Delete and update policy.** A `delegated-child` access is an ordinary grant,
not plugin-owned control-plane state: the account holder and the delegate may
update or revoke it, and the app may revoke itself (no access can update
itself), through the standard access rules, and a
revoke cascades to the accesses the app created `[DCH06]`, `[DCH08]`,
`[DCH09]`, `[DUG04-05]`, `[DAD05-07]`. The plugin-owned kinds (control,
delegate token, invite capability, notify, and any unknown kind) stay
protected. The attribute propagates: an access a `delegated-child` access
creates is stamped with the same relationship, `viaAccessId` naming its
creator. Such an access cannot detach the delegation: the genuine-login gate
above is unchanged `[DCH11]`. If the account holder later signs in to the same
app on the same device, the existing delegated access is reused (the lineage
attribute is not compared as app data) and still ends with the delegation
`[DCH10]`.

**Revocation cascade at detach.** Detaching a delegate deletes, right after
the delegate token, every `delegated-child` access of that relationship, at
any depth, and nothing else: accesses the account holder granted are
untouched `[DCH12]`, `[DDCH1]`. Ending the delegation therefore ends every
grant made through it, so no third-party access outlives the authority that
created it. This is a behaviour change for apps that held such an access
(announced as breaking in the open-pryv.io changelog); the holder can grant
the app again from a genuine login.

**A pending invite ended while it is accepted** (open-pryv.io 2.0.0-rc.102,
commits `1639bcf2`, `07e62c93`). Up to
2.0.0-rc.101 a cancel (`delegations.cancelInvite`, or the owner's detach of a
pending invite) that raced the delegate's accept could leave the control
access, and a delegate token obtained meanwhile, alive without their record:
an owner-equivalent token outliving the relationship it came from. The cancel
now removes, after the record, the delegate token (its session first), the
`delegated-child` accesses and the control accesses of that relationship; a
token issue that finds the relationship ended while it ran removes the token
it minted and answers `410 delegation-not-active` `[DCRC1]`..`[DCRC5]`,
`[DCOL1]`. The core-to-core status call of a controlled account also answers
only while its relationship is active `[DCSA1]`, `[DCSA2]`.

**Cross-account consents a delegate gives (CMC accept).** Since open-pryv.io
2.0.0-rc.30 (`9ba9c78c`), a delegate may give the consent a cross-account
messaging request asks for, writing `consent/accept-cmc` on the controlled
account with its delegate token. (An app or shared access the delegate granted
is still refused by the CMC personal-token gate, as any app token is.) The
consent is recorded on the subject's account:

- **The data grant carries the lineage.** The grant the accept mints carries
  `clientData.delegation = { kind: 'delegated-child', relId, delegate,
  viaAccessId }` beside `clientData.cmc`, taken from the authenticated token,
  never from the request, exactly as for an access created through
  `accesses.create`. `accessInfo` with the grant's token reports `{
  isDelegatedAccess: true, controlledUsername, delegate, grantedVia: 'app' }`,
  so the requester can tell a delegate gave the consent `[DCH15]`.
- **The accept event names who approved.** It carries `content.approvedBy = {
  delegate: { username, hostSlug }, relId }` (`hostSlug` when known), stamped
  by the server when the event is written; a client-supplied `approvedBy` is
  dropped on create by any token, an update keeps the stored value, and an
  accept the account holder writes carries none `[DCH16]`.
- **An accept in progress when the delegation ends does not complete.** The
  relationship is checked before and after the grant is minted; if the
  delegation was detached in between, no grant is left and the accept fails
  with `cmc-handler-delegation-ended` (not retried).
- **The consent ends with the delegation, unless the account holder keeps
  it.** Detach deletes the relationship's consent grants that the account
  holder did not keep (see the review below) together with its other
  `delegated-child` accesses,
  synchronously, before it answers. Since open-pryv.io 2.0.0-rc.53 the delete
  is the `accesses.delete` deletion, as for every CMC teardown (the access is
  marked deleted and listed with `includeDeletions`, its webhooks and alias
  released); earlier releases removed the row outright. When such a grant is
  delegable, the accesses the requester derived from it are deleted with it
  since 2.0.0-rc.52 `[MAAC]`. Each requester then receives
  `consent/revoke-cmc`, as for a consent withdrawn with `accesses.delete`;
  delivery never holds the detach `[DCH18]`, and since 2.0.0-rc.53 a notice
  the requester could not take is queued and re-sent by the retry loop
  (https://github.com/pryv/open-pryv.io/issues/157; see
  `context/cmc-consent-primitives.md`). A grant swept by a detach in the short window before the
  requester's back channel is established is revoked without notice; the
  requester learns of it on first use of the token.
- **The account holder reviews the delegate's consents at detach**
  (open-pryv.io 2.0.0-rc.31, `b77320df`). `delegations.detachDelegate {
  username, keepAccessIds? }` names the consent grants the delegate gave that
  the account holder keeps; nothing is kept by default. Every id must be a
  consent grant of the relationship being removed (a CMC data grant carrying
  this relationship's lineage), otherwise the whole call is refused before
  anything is written: `400`, `delegation-invalid-keep-list` `[DCH23]`.
  From open-pryv.io 2.0.0-rc.100 (merges `08401ce4` and `aecfef5a`) each id must be the grant's current one:
  with its serial once updated, bare only when never updated; otherwise the
  same refusal, with `data.currentSerial`, nothing changed `[CSERD1]`,
  `[DDK11]`. The delegate's token can widen a grant it gave after the holder
  read it: such a grant is not kept by the id the holder read `[CSERD2]`, and
  one updated while the detach runs is not kept `[DDK12]`. An empty list is
  never refused for this. Before, an id with a serial made the whole call fail
  (the delegate stayed), and the bare id kept the grant whatever its version. A
  kept grant loses `clientData.delegation` and becomes the account holder's
  own consent: `access-info` no longer reports a delegation, the requester is
  told nothing, and the accept event records `content.ownerConfirmedAt`
  (`approvedBy` stays as history) `[DCH21]`. A grant not kept is deleted and
  notified as above, and its accept event records `content.withdrawal = {
  at, by: 'delegation-detach', relId }` `[DCH22]`, `[DDK07]`. The other
  `delegated-child` accesses (apps the delegate authorized) are not part of
  the review and are deleted whatever the keep list. The reference account
  app opens the review with nothing preselected and does not offer Keep for
  a consent whose delivery to the requester never completed (its retry after
  the detach fails), and removes nothing if the consents cannot be listed
  (app-web-user-account tests `[DKP7]`, `[DKP8]`); a deployment using its own
  account UI must offer the same review.
- **The record is server-owned.** `approvedBy`, `ownerConfirmedAt` and
  `withdrawal` on the accept event are written by the server only: by any
  token, the account holder's and the delegate's included, they are dropped
  on create, kept as stored on update, and never added by an update
  `[DCH24]`, `[APB08]`..`[APB12]`.
- **What remains on the subject's account after detach.** The accept event
  of each consent the delegate gave (with `approvedBy`, `dataGrantAccessId`,
  and either `ownerConfirmedAt` or `withdrawal`) and the audit row of
  `delegations.detachDelegate`.
- **Consent invites in the authorisation request** (open-pryv.io
  2.0.0-rc.32, `6496ffbb`). An app's auth request may carry `cmcInvites`;
  an invite with `for: 'target'` is accepted by the authentication page with
  the delegate token on the managed account, so it is a delegate accept like
  any other, recorded as above `[RCI1]`. See `context/cmc-consent-primitives.md`.

**Grant paths a delegation may not use.** Some paths create durable grants
and cannot record the lineage attribute, so a grant made there would survive
the end of the delegation. A delegate token and any access granted through a
delegation are refused on them, and only the account holder can grant there:

- OAuth2 consent (`POST /oauth2/authorize/accept`): `403 access_denied`, and
  nothing is minted `[OE27]`;
- writing `consent/scope-update-cmc` (widening a CMC grant) or
  `consent/request-cmc` (publishing a CMC offer, whose capability and
  back-channel accesses are written the same way): `400 invalid-operation`
  with `delegation-grant-requires-owner` `[DCH14]`, `[DCH17]`, `[DDG01-03]`.
  `consent/accept-cmc` left this list in open-pryv.io 2.0.0-rc.30 (above).
  Up to 2.0.0-rc.101 `events.update` was not covered: such a token could
  change an event's type into one of these two, or edit one the account
  holder wrote, which is read again when the counterparty accepts (so an
  edit could widen what the account grants, without the lineage). From
  2.0.0-rc.102 (commits `1639bcf2`, `07e62c93`) an update by such a token of an event whose stored or new type is
  one of them is refused the same way `[DDG05]`, `[DUPG4]`, `[DUPG5]`; the
  exemption for a group member's own invites (below) is unchanged.

**Delegates as administrators of a group account** (open-pryv.io
2.0.0-rc.53, release commit `61fb28dd`,
https://github.com/pryv/open-pryv.io/issues/158; see
`context/workforce-access-patterns.md`, Pattern 3). A member joins a group
account through a CMC membership request that the group accepts; a delegate
of the group account may accept it, since that is a `consent/accept-cmc`, and
the membership then carries the delegation lineage like any grant a delegate
accepts, with `clientData.cmc.membership.approvedBy` naming the delegate and
the delegation `[MB32]`. Detaching that delegate ends the memberships it
approved unless the account holder keeps them (`keepAccessIds`), tells each
member, and deletes the member's accesses on patient accounts (sweep reason
`detach`) `[GA23]`. A delegate cannot approve a membership requested from
their own account `[MB34]`. The rules above are unchanged: a delegate still
cannot publish an invite (`consent/request-cmc`), so the group's patient
invites are written by its members; a membership a delegate approved is not
a delegate token for those invites (the delegation grant guard exempts
`consent/request-cmc` written through a membership, and nothing else)
`[DDG04]`.

What stays on your plate: the auth page that offers "who is this for?" is the
platform's reference auth UI; a deployment using its own auth UI decides
whether to offer it. The age of the subject, and whether a given delegate may
consent for a given app, remain your determination (Pryv does not verify
either).

## Where this shows up in the matrix

- **GDPR Art.8** (child's consent / parental holder of responsibility) — a
  parent or guardian holds an owner-equivalent delegate token over a minor's
  account, with per-delegate audit attribution, and the minor reclaims sole
  control at majority through a genuine login (which lets them detach the
  guardian). Pryv still does not verify age; delegation is the *control*
  mechanism, not age verification.
- **HIPAA §164.502(g)** (personal representatives) — a personal representative
  acts on behalf of an individual through an owner-equivalent delegate token,
  audited per representative, and revocable by the individual via a genuine
  login.
- **Access-control / authentication rows** (GDPR Art.7 + Art.32,
  HIPAA-Security §164.312(a)(1) + §164.312(d), SOC 2 CC6.1 / CC6.2 / CC6.3,
  ISO 27001 A.5.15 / A.5.16) — delegation adds a new token class (the delegate
  personal token) whose defining access-control property is the
  genuine-login-gated, authoritative detach. Accesses granted through a
  delegation add the lineage attribute, its revocation cascade at detach, and
  the owner-only grant paths (OAuth2 consent, CMC scope-update / offer). CMC
  data grants a delegate accepts carry the same lineage and end with the
  delegation (open-pryv.io 2.0.0-rc.30), unless the account holder keeps them
  in the detach review (rc.31).
- **Consent rows** (GDPR Art.7 + Art.8): a delegate may give a cross-account
  consent for the managed account; the accept event names the delegate
  (`approvedBy`); at detach the account holder keeps or withdraws each such
  consent, nothing kept by default, and the accept event records the outcome
  (`ownerConfirmedAt` or `withdrawal`), with the requester notified of a
  withdrawal. Consent invites carried in the auth request are decided one by
  one (rc.32).
- **Audit rows** (HIPAA-Security §164.312(b)): actions taken by an app
  granted through a delegation name the delegate on the controlled account's
  audit record.
- **Capacity and provisioning rows** (ISO 27001 A.8.6, SOC 2 CC6.2, GDPR
  Art.32), from open-pryv.io 2.0.0-rc.99: pending invites bounded and expiring, relationships read by status,
  controlled-account creation under the registration policy and a daily
  limit (see "Bounded invites and controlled-account creation" above).
- **Termination and erasure rows** (HIPAA-Security §164.308(a)(3)(ii)(C) and
  §164.312(a)(1), GDPR Art.17 and Art.32, SOC 2 CC6.2, ISO 27001 A.5.15 /
  A.5.16), from open-pryv.io 2.0.0-rc.107: a
  relationship bound to the delegate account, its credentials retired when
  that account is gone, the teardown of a deleted account retried, and the
  operator's `audit-delegates` (see "Bound to the delegate account, not its
  name" above).
