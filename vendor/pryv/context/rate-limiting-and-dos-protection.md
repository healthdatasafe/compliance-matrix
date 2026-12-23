# Rate limiting / API throttling / DoS protection

**Traffic shaping stays at the edge; Pryv enforces targeted
in-code budgets.** General rate limiting and DoS protection
(volumetric traffic, per-token request rates, WAF rules, DDoS
scrubbing) are handled at the reverse-proxy / WAF / API-gateway
layer, not inside open-pryv.io. Since open-pryv.io 2.0.0-rc.47
(updated 2026-10-13), Pryv does enforce **targeted budgets on the
abuse paths it can count correctly**: failed passwords per account
and per client address (counted across all cores), pending access
requests per address, pending MFA sessions per account, batch,
paging, upload and socket.io message sizes; 2.0.0-rc.50 added an
invitation-check budget, a `webhooks.test` interval, a preview
pixel cap and render concurrency, an SMS cost cap per core and a
restart backoff for crashing workers; 2.0.0-rc.87 bounds password
checks per API worker and, on PostgreSQL, the
database time of an API request; 2.0.0-rc.90 caps the calls
running at once per account, per access and per socket.io connection,
socket.io connections per access and per account, the nesting and
size of call parameters, the depth and size of an account's stream
tree, the stream ids of one event, idle connections, streamed audit
reads per access and the mail a caller can make a core send, and, on
a multi-core platform, caches routing lookups per process and limits
the embedded DNS's lookup answers per client network. The
rc.47 and rc.50 budgets came
out of the 2026 code-level security review (`code-security-review-2026.md`).
Before 2.0.0-rc.47 the only in-process throttle was the per-account
MFA backoff (2.0.0-rc.27). See "What is in Pryv-side scope today"
below; the edge recipes remain the recommended front.

## Why general traffic shaping stays at the edge

General in-process rate limiting inside Pryv was considered and
rejected for two reasons. The targeted budgets below avoid the first
by keying on the account (counted on its home core) or by sharing the
counter through the platform database:

1. **Multi-core load distribution makes in-process throttling
   mis-fire.** When a deployment spans N cores behind a load
   balancer, each core sees only its share of the traffic. A
   per-core counter sees `1/N` of the actual incoming rate; a
   "true" cross-core rate-limit needs shared state (Redis,
   PostgreSQL row, rqlite key, all of which add a hot-path
   dependency that itself becomes a DoS target). Cross-region
   multi-hosting (Pryv's data-residency feature) makes a shared
   counter even more pathological.

2. **DoS / abuse signatures are operator-specific.** What counts
   as "abusive" depends on the workload: a research consortium
   running batch imports has legitimate 10K-events/min bursts;
   a consumer health app should never see one user generate
   100 events/sec. Pryv-side defaults would mis-fire for both.

The right place for traffic shaping is **the layer that already
sees all traffic before sharding**, the reverse proxy / API
gateway / WAF. Those tools (Cloudflare, AWS WAF, nginx `limit_req`,
HAProxy, etc.) are purpose-built for this, already deployed by the
operator for other reasons (TLS termination, geo-routing,
WebSocket upgrades), and tunable per the operator's actual traffic
profile.

## What the operator handles

Standard operator-side protections that compose with Pryv:

- **Per-IP rate limits**: nginx `limit_req_zone`, HAProxy
  `stick-table`, Cloudflare Rate Limiting Rules.
- **Per-token rate limits**: same tools, keyed on the
  `Authorization` header value rather than the source IP.
- **Per-route rate limits**: heavier limits on
  `/auth/login`, `/reg/access`, `events.create` than on read
  endpoints.
- **WAF rules**: OWASP CRS, custom rules blocking known abuse
  signatures (e.g., paths Pryv doesn't expose; user-agent
  blocklist).
- **Account-lockout policies**: `fail2ban` watching the reverse
  proxy's access log + banning IPs that exceed N auth failures in
  T minutes (the published recipe's jails read the nginx log, not
  Pryv's audit log). fail2ban is the trigger + banner; Pryv's own
  per-account and per-address password budgets (since rc.47) apply
  behind it.
- **DDoS scrubbing**: Cloudflare, AWS Shield, etc., at the edge
  CDN layer.
- **Burst / cost protection**: request size limits, max-events-
  per-batch caps, slow-loris timeouts. Already in nginx /
  Cloudflare defaults; operator tunes per workload.

Multi-core deployments behind a single edge layer (single Cloudflare
zone, single load balancer) handle the "where to keep the counter"
problem cleanly, the edge sees all traffic.

## What Pryv contributes

Pryv-side contribution to the operator's DoS / rate-limiting
posture is in the **detection layer**, not the enforcement layer:

- **Audit log of API calls.** The audit row of each call on an
  account (not high-frequency series or previews) includes timestamp, access reference,
  method, key request fields. SIEM tools consume this to drive
  policy (fail2ban, in the published recipe, reads the proxy log
  instead).
- **Observability emitter** (when configured). Per-core, per-method
  request rate + latency + error rate metrics feed
  capacity-management dashboards + anomaly-detection rules.
- **Access primitive for revocation.** When abuse is detected,
  `accesses.delete` cuts off the offending token immediately;
  audit log records the revocation.
- **Failed-auth visibility.** Failed `auth.login` / failed token
  validation surfaces in the audit log so the operator's rate-
  limit policy has a feed.

## Matrix rows that lean on this

Rows whose `detail` should call out the operator-side responsibility
+ the Pryv-side detection contribution:

| Scope | Row | Today | After update |
|---|---|---|---|
| iso-27001 | A.8.6 capacity management | F: Infrastructure \| Medium | unchanged; clarify "reactive scaling, not protective throttling" |
| iso-27001 | A.8.21 network services security | F: Infrastructure \| Medium | unchanged; spell out operator-side rate-limit responsibility |
| iso-27001 | A.5.7 threat intelligence | F: Evidence \| Low | unchanged; cite audit feed for operator's threat-intel programme |
| hipaa-security | 164.308(a)(5)(ii)(C) login monitoring | F: Evidence \| Medium | unchanged tier; cites the Pryv-side MFA backoff (rc.27) and, since rc.47, the per-account and per-address password budgets (corrected 2026-10-13: the row said Pryv did not throttle passwords) |
| hipaa-security | 164.308(a)(6)(i) incident procedures | F: Evidence \| Medium | unchanged; same framing |
| hipaa-security | 164.312(d) authentication | Implemented \| High | unchanged; mention failed-auth visibility + fail2ban pattern; cites the Pryv-side MFA backoff, atomic TOTP consumption and boot-time `services.mfa` check (rc.27) |

## What is in Pryv-side scope today

- HTTPS body size limits (Express body-parser defaults).
- Connection timeouts at the Node.js HTTP server layer: Node's
  defaults, plus, from 2.0.0-rc.90, an idle timeout
  on HTTP connections (`http.responseIdleTimeoutMs`, see "Stalled
  readers" below). Slow-client timeouts on requests still belong at
  the proxy.
- The Lets-Encrypt + bootstrap-bundle layers don't expose
  unauthenticated mutation endpoints; the public surface is small.
- **Per-account MFA backoff** (open-pryv.io 2.0.0-rc.27, `6231a37c`,
  `aa445c43`). Pryv itself throttles second-factor guessing: after
  `services.mfa.attempts.backoff.freeFailures` failed second factors
  (default 3) within `perAccountWindowSeconds` (default 900 s), each
  further failure delays the next attempt, doubling from `baseSeconds`
  (2 s) up to `maxSeconds` (300 s); `mfa.verify` / `mfa.confirm` /
  `mfa.challenge` answer 429 `too-many-attempts` with `Retry-After`
  meanwhile. It is a delay, never a lockout (a password holder cannot
  lock the real user out; a success clears it). The counter is keyed
  on the account and lives on its home core, so the multi-core
  objection above does not apply to it. The `attempts` block is
  platform-wide policy (same values on every core);
  `backoff.maxSeconds: 0` disables it when you throttle at the edge
  instead.
- **The limiters in the platform store** (open-pryv.io 2.0.0-rc.104,
  master `5c2a076b`). The
  `services.mfa.attempts.*` and `auth.passwordAttempts.*` keys (the
  per-address budget included) can be held once for every core, by an
  owner with a recent second factor. A store value is never laxer than
  the default of the release (`freeFailures` 5 and 3 at most, `baseSeconds`
  2, `maxSeconds` 300, the windows 900 s at least, `perIp.maxFailures` 3
  to 30, `perSession` 1 to 5), so the store cannot switch a limiter off;
  a core whose own files set a stricter value keeps it (per key: a core
  that tunes a block writes every key of it); a core that throttles at
  its edge and sets 0 in its files pins the key
  (`platform.configStore.localOnly`), or a store value applies there
  `[PCF3]`, `[PCF13]`, `[SYPF2]`, `[SYPF3]`, `[SYPF15]`.
- **Failed passwords, per account** (open-pryv.io 2.0.0-rc.47).
  Sign-in, `account.changePassword` (old password), the MFA step-up
  by password and `mfa.recover` count on one tally; after
  `auth.passwordAttempts.freeFailures` failures (default 5) within
  `windowSeconds` (900), the next attempt answers 429
  `too-many-attempts` with `Retry-After`, without checking the
  password, for `baseSeconds` (2) doubling up to `maxSeconds` (300;
  `0` disables). A delay, never a lockout; a success clears it.
  Tests `[CEPB1]`..`[CEPB6]`.
- **Failed passwords, per client address** (2.0.0-rc.47). Past
  `auth.passwordAttempts.perIp.maxFailures` failures (default 30)
  within `perIp.windowSeconds` (900), from one IPv4 address or IPv6
  /64, whatever the account and **across all cores** (the counter
  lives in the platform database), those calls answer 429 until the
  window ends. Tests `[CEPI1]`..`[CEPI8]`.
- **Credential methods are not batchable** (2.0.0-rc.47): `auth.login`,
  `mfa.recover` and the other credential-taking methods answer 400
  inside a batch call or over socket.io, so a batch can no longer
  carry many guesses past an edge limit that counts HTTP requests
  `[CEDB1]`, `[SION5]`. A batch holds at most 1000 calls and its
  results are bounded by `limits.batch.maxTotalItems` `[CEDB5]`,
  `[CEDB6]`.
- **Unauthenticated entry points** (2.0.0-rc.47, rc.50): one address
  holds at most `access.maxLiveRequestsPerIp` live `/reg/access`
  requests (default 50), and an unread request lives
  `access.unopenedRequestTtl` (600 s) `[RAI1]`, `[RAU1]`. Any read
  opens a request by default, the app's own polls included; from the
  release 2.0.0-rc.90, `access.openedOnlyByAuthPage: true`
  (default `false`) lets only the auth page's read (`?authPage=1`)
  open it, so polling no longer keeps unseen requests alive for the
  hour `[RAU3]`, `[RAU4]` (a courtesy flag anyone can add; the
  per-address budget is unchanged);
  `POST /access/invitationtoken/check` allows 10 checks a minute per
  address `[IVCK1]`; password reset requests were already budgeted
  per account and per address (2.0.0-rc.43). Since 2.0.0-rc.58 the
  external-id lookup `POST /reg/ext-id/cores` (no credentials) and the
  refused claims of `account.externalIds.claim` / `.replace` share a
  budget of 10 a minute per address, kept by each core (a successful
  claim does not count); past it `429 too-many-attempts` with
  `Retry-After` `[XIDLU2]`, `[XIDLU3]`. It bounds how fast a holder of a
  namespace key can test candidate values of a small id space. Since
  2.0.0-rc.59 the `not-holder` refusals of a forced-mode sign-in count
  in the same budget (a `token-invalid` refusal does not) `[XIDFF8]`.
  From open-pryv.io 2.0.0-rc.100 (master `c0b31a3e`, `2389869b`) the budget no longer depends on the
  transport: the claim methods count their refusals themselves (before,
  only the HTTP route did, so a batch call or socket.io carried
  refusals uncounted), the claims are also budgeted per account (10
  refusals a minute), and `auth.extIdCores` is refused inside a batch
  call or over socket.io `[XIDLU4]`, `[XIDLU5]`, `[XIDLU6]`. What that
  means for an implementer: users behind one NAT, or a bridge server
  claiming for many accounts, share one address budget (ten lookups or
  refusals refuse every claim from that address, successful ones
  included, for up to a minute), and claims sent at the same time each
  pass the check before any refusal is counted, so a concurrent burst
  can exceed 10 by its concurrency.
- **Per-account caps**: `services.mfa.sessions.maxPendingPerUser`
  pending MFA logins (default 5) `[MCPU1]`; SMS sends per session,
  per user, per destination (platform-wide since 2.0.0-rc.50) and per
  core (`services.mfa.methods.sms.sendLimits.perCorePerHour`, default
  100, the toll-fraud cost cap) `[MSSL1]`, `[MSSL11]`;
  `webhooks.test` once per webhook interval `[WHTT1]`. From the release
  2.0.0-rc.90, at most `webhooks.maxPerAccess` webhooks per access
  (default 10) and `webhooks.maxPerUser` per account (default 100), past
  either `webhooks.create` answers `400 invalid-operation`, and at most
  `webhooks.maxScopes` scopes per webhook (default 20, `400
  invalid-parameters-format` on create and update); webhooks already
  stored keep working, `0` turns each off `[WHLM1]`..`[WHLM3]`.
- **Per-membership budgets, CMC group accounts** (2.0.0-rc.79): the
  member accesses a group's core mints on patient accounts
  (`consent/member-access-cmc`) are paced per membership, counted for
  the whole core: new accesses (`cmc.memberAccess.mintBurst`, default
  5000, then `ratePerMinute`, 1000 a minute) and requests of any kind
  (`askBurst`, 10000, then `askRatePerMinute`, 3000 a minute); past
  either, `429 too-many-attempts` with `Retry-After` `[GA16]`, `[GA17]`,
  `[MA20]`, `[MA22]`. The request budget bounds the work a runaway
  member client causes on the group's core; neither budget limits
  which patients a membership reaches (its expiry and revocation do).
  An `info` log line (`cmc/memberMintBudget`) marks a membership that
  falls below half its new-access burst, for operators who alert on
  bulk minting.
- **Delegation invites and created accounts** (2.0.0-rc.99): an account holds at most
  `delegation.maxPendingInvitesReceived` pending delegation invites
  received (default 50) and `delegation.maxPendingInvitesSent` sent
  (default 20), past either `429 delegation-too-many-pending-invites`;
  invites expire after 30 days; one account creates at most
  `delegation.accountCreation.maxPerDay` controlled accounts a day
  (default 20, `429 delegation-too-many-accounts-created` with
  `Retry-After`), counted in the platform store; a creation refused for a
  wrong invitation token or for an email held by another account counts,
  and, from open-pryv.io 2.0.0-rc.103,
  so does a creation whose account could not be removed after its record
  failed to write (see `context/delegation-model.md`).
  0 or below means the default, not "off"; a malformed value stops the
  delegation methods from starting. See `context/delegation-model.md`.
- **Resource bounds**: `events.get` `limit` / `skip` within 0..100000
  and PostgreSQL results streamed through a cursor `[EGLV1]`,
  `[EGLC1]`; uploads limited to one event part and `uploads.maxFiles`
  files (default 10) with the size limit applied by default
  `[MPLM3]`, `[MPLD1]`; socket.io namespaces restricted to user names
  and messages to `socketIO.maxMessageBytes` `[SION1]`, `[SION4]`;
  previews refuse images over `eventFiles.previewsMaxInputPixels`
  and render at most `eventFiles.previewsRenderConcurrency` at once
  `[PVPX1]`, `[PVRQ1]`; the embedded DNS bounds its TCP connections
  (`dns.tcpMaxConnections`, 2.0.0-rc.46).
- **Password checks per API worker** (2.0.0-rc.87).
  Password hashing and verification, and OAuth client-secret
  verification, run at most `auth.passwordCheckConcurrency` at a time
  per API worker (default 2), with up to `auth.passwordCheckQueue`
  calls waiting (default 50, at most 10 s). Past that the call is
  refused without checking anything: the API answers `429
  too-many-requests` with `Retry-After: 5`, the OAuth token,
  introspection and revocation endpoints `503 temporarily_unavailable`
  with `Retry-After: 5` `[CLIM2]`, `[PCLM1]`, `[OPCL2]`, `[OPCL3]`. A
  refusal is not a failed attempt: no tally, no delay, never
  `invalid-credentials` or `invalid_client` `[PCLM2]`. It bounds the
  CPU and thread pool a flood of password checks can take from the
  other requests of the worker; it does not limit who may try. Keep
  the concurrency below the thread pool size (`UV_THREADPOOL_SIZE`,
  16 in the Docker image, 4 otherwise; the boot warns otherwise);
  `0` disables it.
- **Database time per API request, PostgreSQL** (same release; on by
  default). A statement issued while serving an API, HFS or previews
  request is stopped after
  `storages.engines.postgresql.statementTimeoutMs` (default 30000 ms)
  and a transaction left idle is closed after
  `idleInTransactionTimeoutMs` (default 60000 ms); the request answers
  `503 api-unavailable` (no `Retry-After`: the statement was rolled
  back) and logs one warning line with the statement text, never its
  parameters. Streamed reads are limited per batch of rows, so a long
  download is not cut. Up to 2.0.0-rc.100 a streamed read (`events.get`,
  the audit reads) stopped this way inside a batch call, over socket.io
  or in an in-process call answered `unexpected-error` instead; from
  open-pryv.io 2.0.0-rc.101 (`64ead5a0`) it answers
  `503 api-unavailable` there too, the batch's other
  calls served `[STMC3]`, `[RS2T]`. Account deletion, the background jobs, boot-time
  schema work, `system.checkPlatformIntegrity` and the command-line
  tools are not limited; they run on a small separate pool (up to 2
  more connections per pool: leave the headroom in `max_connections`).
  `0` switches a limit off. It bounds a runaway or orphaned statement
  and how long one request holds a connection, not many slow requests
  in a row. Tests: storage engine `[PGLM1]`..`[PGLM5]`,
  `[PGSS1]`..`[PGSS4]`, `[PGSI1]`..`[PGSI4]`, `[PGSX1]`, `[PGSX2]`;
  `[UNXS1]`..`[UNXS4]`, `[MNSC1]`..`[MNSC3]`, `[STMC1]`, `[STMC2]`.
- **Calls in progress per account and per access** (2.0.0-rc.90; on by default). Authenticated calls running at once on
  an API worker (HTTP, socket.io, a batch counted once and its inner
  calls not again) are capped per account
  (`limits.requests.maxInflightPerUser`, default 64) and per access
  (`limits.requests.maxInflightPerAccess`, default 32: half the
  account's budget, so one shared token cannot keep the owner out).
  Past either the call answers `429 too-many-requests` with
  `Retry-After: 1` without running; clients retry the extra calls.
  Calls without an access (`auth.login`, password reset) are not
  counted; a streamed read counts until it has been sent (a result
  never read is let go after 10 minutes, with a warning) `[APLM3]`,
  `[APLM4]`, `[APLM5]`, `[APLM7]`, `[APLM8]`, `[APLM9]`. `0` disables
  each.
- **Shape of call parameters** (same release). Parameters nested
  deeper than `limits.json.maxDepth` (default 64; the parameters object
  is level 1) or holding an object with more than
  `limits.json.maxObjectKeys` keys (default 10000) answer `400
  invalid-parameters-format` before the method runs, so deeply nested
  content no longer reaches recursive code `[APLM1]`, `[APLM2]`,
  `[APLM6]`. `0` disables each.
- **socket.io ceilings** (same release; per server process, `0` turns
  each off). Connections per access (`socketIO.maxConnectionsPerAccess`,
  default 20) and per account (`socketIO.maxConnectionsPerUser`,
  default 100): past either a new connection is refused at the
  handshake, `connect_error` carrying `data.id: 'too-many-requests'`; a
  disconnect frees the slot `[SIOL1]`..`[SIOL4]`. Calls running at once
  on one connection (`socketIO.maxInflightCallsPerConnection`, default
  16): past it a call answers `too-many-requests` without running
  `[SIOL5]`. Scopes per connection (`socketIO.maxScopesPerConnection`,
  default 100): a `subscribe` past it is refused with
  `invalid-operation` and adds none of its scopes; a scope key over 256
  characters answers `invalid-parameters-format` `[SIOL6]`, `[SIOL7]`.
  A burst of access changes re-checks an account's open connections at
  most once per second `[SIOL8]`.
  These caps bound concurrent work per worker, not request rates: per-token
  request rates on data routes stay at the edge.
- **Stream tree and stream ids per event** (2.0.0-rc.90; on by default, `0` turns each off). A stream sits at
  most `limits.streams.maxDepth` levels deep (default 32, a root
  stream is level 1), on creation and on a move (the moved subtree
  counts); an account holds at most `limits.streams.maxPerAccount`
  streams in its own store (default 10000, trashed ones and its
  built-in account streams included; streams of other data stores
  are not counted). Past either `streams.create` / `streams.update`,
  and `accesses.create` / `accesses.update` creating a stream from a
  permission's `defaultName`, answer `400 invalid-operation` naming
  the limit `[STLM1]`, `[STLM2]`, `[STLM3]`, `[STLM5]`, `[STLM6]`. An
  event carries at most `limits.events.maxStreamIds` distinct stream
  ids (default 100, duplicates count once); past it `events.create` /
  `events.update` answer `400 invalid-parameters-format` `[STLM4]`. A
  cap refuses the write; streams already stored stay
  readable. Soft limits: creates running at once can pass a cap by a
  few streams.
- **Stalled readers** (same release; on by default, `0` turns each
  off). An HTTP connection with no traffic either way for
  `http.responseIdleTimeoutMs` (default 120000 ms) is closed, so a
  client that stopped reading a response no longer holds its database
  cursor and call slots for as long as it keeps the connection open
  `[RIDL1]`. The timer runs on traffic: a call whose server-side work
  sends nothing for longer is cut as well, so keep the value above
  your slowest call; socket.io websocket connections are not
  affected. From open-pryv.io 2.0.0-rc.101 the requests of an adapter
  route whose `idleTimeoutMs`
  is longer keep their client connection open that long, then get the
  server's value back `[ADIT1]`, `[ADIT2]`. One access runs at most
  `limits.audit.maxConcurrentReadsPerAccess` streamed audit reads at
  once per worker (default 1; `events.get` on `:_audit:` streams). A
  read past it waits for a slot, served oldest first, up to
  `limits.audit.maxReadWaitMs` (default 30000 ms; `0` refuses at
  once): parallel reads from one client run one after the other and
  all succeed `[RIDL4]`, `[RIDL5]`; only a read that gets no slot
  within the wait answers `429 too-many-requests` `[RIDL2]`,
  `[RIDL3]`.
- **Mail a caller can trigger** (same release; on by default, `0`
  turns each off). Registration codes (`auth.emailChallenge`) per
  client address:
  `account.emailVerification.registrationCodesPerIpPerHour` (default
  10), past it `429 too-many-attempts` with `data.reason: 'ip-limit'`
  `[MLBG1]`. Verification mails per account to distinct addresses:
  `account.emailVerification.addressesPerAccountPerDay` (default 10;
  an address already mailed that day is free), past it an address
  added with `account.update` gets no mail (it is still added) and
  `emails.resend` answers `429 too-many-attempts` with `data.reason:
  'account-address-limit'` `[MLBG2]`. A breaker per core:
  `services.email.maxPerHour` (default 500), counted separately for
  registration mails (codes and welcome) and account mails
  (verification and password reset), so a flood of registration codes
  cannot stop password resets; past it the mails of that class are
  refused for the rest of the hour (`429 too-many-requests` where the
  request waits for the mail; the welcome mail is skipped) and each
  API worker logs one warning `[MLBG3]`, `[MLBG4]`, `[MLBG5]`.
  Notices the platform sends on its own (deletion reminders, MFA
  changes, transfers) are not counted nor stopped. Size the breaker
  above your busiest legitimate hour (a gated registration costs two
  registration mails). The per-address code budget reads the client
  address through `http.trustedProxies` like the others: behind a
  shared address (clinic or campus NAT) raise it.
- **Verification codes of account addresses** (open-pryv.io 2.0.0-rc.99).
  The short code of a verification mail (`XXXX-XXXX`) is accepted by
  `POST /{username}/account/verify-email` with no access token. A code
  dies after `account.emailVerification.codeMaxAttempts` wrong tries
  (default 5, bounds 1 to 20) `[VECD7]`; past
  `account.emailVerification.codeFailuresPerDay` wrong tries on one
  address of one account within a day (default 10, bounds 1 to 100)
  codes for it are refused uncompared and new mails carry the link only
  `[VECDA]`, `[VECDI]`. A value below 1 means the default: the budgets
  cannot be turned off. They are kept in the platform store, so they hold
  across cores. There is no per-client-address budget: anyone who knows
  a username can spend an address's code budget for the day (one try on
  every address awaiting proof when the call names none `[VECDJ]`); the
  link is not affected `[VECD7]`. Rate-limit `/account/verify-email` at
  the edge.
- **Routing lookups and DNS answers, multi-core** (same release; on by
  default, `0` turns each off). Which core hosts a username used to be
  read from the platform database at its most expensive consistency
  level for every `/{username}/*` request (the `421 wrong-core` check)
  and every embedded-DNS answer for `<username>.<domain>`: requests or
  forged UDP queries for random names each cost a cluster-wide read.
  Each process now caches the answer, a found mapping for
  `cluster.userCoreCache.positiveTtlMs` (default 30000 ms) and an
  unknown name for `cluster.userCoreCache.negativeTtlMs` (default
  5000 ms); concurrent misses for one name share one read, a failed
  read caches nothing `[PUCC1]`..`[PUCC7]`. Uniqueness checks
  (registration, renames) never use the cache; an account moved to
  another core can be routed to its former core for up to 30 s, a name
  just registered can be unknown for up to 5 s. The cached read is
  rqlite `linearizable` (no Raft log entry per read) `[RQRC5]`. A name
  not in the cache still costs one read: a client (IPv4 address or
  IPv6 /64, through `http.trustedProxies`) whose `/{username}/*`
  lookups found no account more than
  `limits.routing.unknownNamesPerClientPerMinute` times in a minute
  (default 60, per API worker) gets `429 too-many-requests` for names
  not already cached until the minute ends; cached names and other
  clients go on `[CUCB1]`..`[CUCB4]`. The embedded DNS answers at most `dns.responseRateLimit.perSecond` UDP
  queries that need a platform lookup (`<core>.<domain>`,
  `<username>.<domain>`, found or not) a second per client network
  (default 20, per /24 IPv4 or /56 IPv6, all names counted together,
  not per identical answer as BIND's response rate limiting does).
  Past it the answers are dropped except every
  `dns.responseRateLimit.slip`-th (default 2), sent truncated so a real
  resolver retries over TCP; a refused query costs no lookup and is
  logged ("UDP lookup answer(s) refused by dns.responseRateLimit")
  `[DRRL1]`..`[DRRL5]`. Other names (apex, static, service, hosted
  sites) and TCP are not limited by it `[DRRL6]`; TCP stays bounded by
  `dns.tcpMaxConnections`. From open-pryv.io 2.0.0-rc.98 the server answers EDNS(0): a query
  carrying an OPT may get a UDP answer up to the size it offers, at
  most 1232 octets `[DNE07]`, `[DNE08]`, and every UDP answer sent whole
  above 512 octets counts against `dns.responseRateLimit.perSecond`
  whatever the name (the apex and static names included), so a forged
  source address cannot draw the larger answers unmetered; answers of
  512 octets or less on those names stay unlimited `[DNE11]`,
  `[DNE12]`. A forged flood of distinct names spread
  over many networks passes the per-network limit, so the server as a
  whole also allows at most `dns.responseRateLimit.missesPerSecond`
  (default 100) UDP lookups a second of names it does not already know
  (not a core, not an account in its routing cache) that found
  nothing, lookups still running counted for at most 5 s; past it such
  queries are refused the same way without a lookup and logged ("UDP
  lookup(s) of unknown names refused by
  dns.responseRateLimit.missesPerSecond"), known names and TCP still
  answered `[DRRL7]`..`[DRRL9]`. An existing account not resolved by
  the DNS in the last 30 s counts as unknown during such a flood, and
  its resolver retries over TCP. Core names, the core of an account,
  `lsc`, the service names and hosted sites are answered from the core
  list the DNS re-reads every 30 s, so these answers cost no platform
  read (a core change is seen within 30 s; a list older than 90 s is not
  used) `[DCIC1]`..`[DCIC4]`.
- **Sizes of stored fields** (open-pryv.io 2.0.0-rc.100, merged on master
  `ad471bb2`; on by default, `0` turns
  each off). `limits.events.maxContentBytes` (10 MiB),
  `limits.fields.maxClientDataBytes` and `maxDescriptionBytes` (64 KiB),
  `limits.accesses.maxPermissions` (1000), `limits.events.maxAttachments`
  (100). Counted as UTF-8 bytes of the JSON (the text for a description), on
  an update of the merged value `[FSZE1]`, `[FSZE2]`, `[FSZE5]`, `[FSZS1]`;
  same rule in a batch call and over socket.io `[FSZE6]`, `[FSZE9]`. New
  writes only: a larger stored item stays readable, updatable and deletable,
  and can shrink or stay, never grow `[FSZE4]`, `[FSZS2]`, `[FSZS6]`. A
  client-side encrypted payload counts as sent (base64: 4/3 of its plain
  size). Media belongs in attachments; an app keeping base64 pictures in
  `content` needs the limit raised or a change.
- **Account quotas** (same release; off by default).
  `limits.account.maxEvents`, `maxAttachmentBytes`, `maxAccesses`, the same on
  every core. Past one, creating an event, attaching a file or creating an
  access answers `403 quota-exceeded` (`data.quota`, `data.limit`)
  `[QTAE2]`, `[QTAE7]`, `[QTAE8]`; with none set nothing is counted
  `[QTAE1]`. Not counted: sign-in and OAuth sessions, the platform's own
  accesses, account fields, other stores (managed, custom) `[QTAE6]`,
  `[MGQT]`.
  *Data protection side*: access, export, rectification and erasure paths
  (GDPR Art. 15, 16, 17, 20) are never refused for a quota, and neither is a
  withdrawal: a `consent/revoke-cmc` naming a relationship the account holds,
  the closing of an open link and a refusal pass (16 KiB each, bounded in
  number), as do a counterparty's deliveries (100 per type and relationship,
  256 KiB each); `accesses.delete` is never refused `[QTAX2]`, `[QTAX3]`,
  `[QTAX5]`..`[QTAX7]`. An update cannot turn such an event into an ordinary
  one `[QTAX4]`. An OAuth consent the account has no room for is refused
  before anything is written or withdrawn `[OEQT]`, `[OPSQ1]`..`[OPSQ3]`.
  *Limits of the claim*: approximate (calls processed at once, and up to 5 s
  of other workers, 1 s for files); not a bound on storage (updates, history
  versions, deletion records); a figure that cannot be counted refuses the
  creation `[QTAE10]`.
- **The report** (same release): `node bin/admin.js limits report`, per core:
  what is stored above each size limit and each account's quota figures,
  usernames and counts only, read-only `[LRPT1]`..`[LRPT5]`. Its output names
  accounts: treat it as personal data.
- **Boot check** (same release): every `limits.*` key must be an integer of 0
  or more, or the core refuses to start; until then an invalid value silently
  became the default `[CKLM1]`, `[CKLM2]`, `[CKLM3]`. A custom storage engine
  must implement the `baseStorage` interface version 3 (version 4 from
  open-pryv.io 2.0.0-rc.103, master `dcc66660`, with `seriesStorage` 2, `fileStorage` 2 and `auditStorage` 2).
- **In the platform store** (open-pryv.io 2.0.0-rc.108, merged on master `8455afaa`): the field sizes and account quotas above can be held once for every core, with a recent
  second factor, applied at once. A row cannot turn a field limit off (minimums: 1024 bytes for `clientData`
  and content, 256 for a description, 10 permissions, 1 attachment); the quotas accept 0 (off). A quota of
  events or attachment bytes is not applied on a core whose data store cannot count it `[PCK20]`. See
  `iso-27001.A.8.6`.
- **Recovery**: a worker that keeps crashing is replaced after a
  delay doubling up to 30 s (2.0.0-rc.50) `[WRBO1]`.

**Client address**: every per-address budget reads the address
through `http.trustedProxies` only. Behind a reverse proxy, list it
there, or every client shares the proxy's budget `[CEPI2]`, `[RAI3]`.

These budgets close specific abuse paths; they do not substitute for
an edge layer (volumetric floods, per-token request rates on data
routes, WAF rules, DDoS scrubbing). Run the edge recipes in front of
any internet-facing core.

## When this stance might change

The targeted budgets above answer the original "no reverse proxy in
front" concern for the authentication and resource paths. A general
opt-in per-core rate-limit middleware (request rates per token or
route) remains a backlog candidate, not filed.

## Reference configs (shipped)

While general in-process rate-limiting stays out of scope, **reference
reverse-proxy configurations** ship with the developer site:
[Rate limiting and DoS protection](https://pryv.github.io/customer-resources/rate-limiting/).
It keys limits on the routes that matter (per IP on login, MFA,
registration, password reset and access requests; per token on data
reads and writes), caps bodies and slow clients, returns a JSON 429,
bans addresses with fail2ban jails reading the proxy logs, gives
limits for three workload profiles (consumer app, B2B research,
hospital) and a load test that proves each limit fires. The same route
table ships as an nginx, an HAProxy, a Traefik and a Caddy
configuration (Caddy with the third-party caddy-ratelimit module), each
with its fail2ban filters and each verified end to end against a
running core. Cloudflare is the one edge without a verified
configuration: the page gives example rate-limiting rules and the
client-address setup for Cloudflare in front, following Cloudflare's
documentation, not tested in front of a core. The open-pryv.io
repository's own `docs/nginx-ingress-sample.conf` is a routing vhost
that rate limits the OAuth2 endpoints only.

## Related primitives

- `audit`: feeds operator-side rate-limit + fail2ban tooling.
- `observability-provider`: surfaces request-rate metrics for the
  operator's monitoring.
- `access`: the revocation primitive when abuse is detected.
