# Proposal: chained / hashed / signed audit log

**Status: shipped in `1d18837d`, released in open-pryv.io 2.0.0-rc.108**
(master merge 2026-12-15; tag on `2c3078a7`, released 2026-12-16). Delivered by
plan 117 (audit log chaining); the macroPryv backlog item
`_plans/XXX-Backlog/COMPLIANCE-AUDIT-LOG-CHAINING.md` (filed 2026-05-19
from the compliance-matrix implementer-perspective gap-probing session) is
archived as `_plans/_archives/117-audit-log-chaining-done.md`. Public
tracking: https://github.com/pryv/open-pryv.io/issues/74 (closed at
release). Every `planned:` chip of this slug is discharged; the rows are
listed in `UPDATE-TRIGGERS.md` Section A, `AUDIT-LOG-CHAINING`.

## What shipped

Layers (1) and (2) below, plus an optional external anchor; no per-row
signature. Primitive `audit-chain` in `docs/pryv-primitives.md`; operator
and auditor guide open-pryv.io `docs/audit-chain.md`.

- **Hash chain, on by default** (`audit.chain.active`, platform-wide):
  every stored audit record, per account trail and the core's platform
  trail, both audit engines, is linked to the one before it by a SHA-256
  hash over every stored field, its position and origin, in the same
  transaction. Genesis bound to the trail id, the count of earlier records
  and the start time. Fail open: a chain failure writes the record outside
  the chain (reported), never loses it.
- **Signed checkpoints, opt-in**: an Ed25519 key per core
  (`audit.chain.checkpoint.privateKeyFile`, `keyId`; `bin/audit-chain.js
  keygen`) signs each trail's head every 1000 records or hour
  (`everyRows`, `everySeconds`); `bin/audit-chain.js checkpoint` signs idle
  trails. Hash-only (no key) is the default.
- **Anchor, optional**: each signed checkpoint appended to `anchorFile`
  and/or written to `anchorCommand` (S3 Object Lock recipe in the guide).
- **Offline verifier**: `bin/audit-chain.js verify` (read-only; `--pubkey`,
  `--anchors`, `--chain-since`, `--json`).
- **Platform trail retention**: each removal verifies its range and leaves
  a prune anchor at its cut.
- **Backup and restore**: imported records linked with origin `restore`
  (unwitnessed history), stated in `account.restored`, head checkpointed.

**Limits, as the guide states them (the matrix claims no more):** no
secret enters a hash, so hash-only does not stop whoever can write the
store and recomputes the chain; without an anchor copy out of reach,
signed checkpoints do not stop someone who deletes or replaces them; not
covered: someone holding store and key, the tail since the last signed
checkpoint (hash chain only), records before the chain (counted, not
protected), records suppressed before they are written, clocks.

**Tiers applied (2026-12-15):** `hipaa-security.164.312(c)(1)` F:Primitive
Medium to High; `164.312(c)(2)` F:Evidence Low to Medium;
`iso-27001.A.5.24` and `soc2.CC7.4` F:Evidence Medium to High;
`hipaa-breach.164.414` F:Evidence Medium to High. Cited without tier
change: `hipaa-security.164.312(b)`, `iso-27001.A.8.15`, `gdpr.Art.30`,
`pipeda.s.10.1`, `soc2.P6.6`, `diga.A1.2.10`, `soc2.PI1.3`, `soc2.PI1.5`,
`hipaa-privacy.164.528`, `iso-13485.7.3.10`.

The sections below are the proposal as filed, kept for history.

## Today's posture (voluntarily missing for now)

The audit log is the matrix's evidence chain for many obligations
(GDPR Art.30, HIPAA-Privacy §164.528, HIPAA-Security §164.312(b)/(c),
HIPAA-Breach §164.414, ISO 27001 A.8.15, DiGA Annex 1.2.10,
PIPEDA Principle 4.1).

Per-user SQLite stores append-only-by-convention. There is no
software-side tamper-detection signal: an administrator with root
on the host can edit the SQLite file. **This is voluntarily missing
today**, audit-log integrity rests on the operator's filesystem-
hardening posture (immutable mounts / append-only flags / file-
integrity monitoring / out-of-band SIEM forwarding).

For HDS hosters + HIPAA business associates this is arguably
sufficient (the operator's ISMS covers host hygiene), but several
auditor patterns ask for a software-side tamper-resistance signal
in addition.

## Direction when shipped

Three composable layers (see the upstream backlog item for the full
treatment):

1. **Hash chain**: each audit row stores `prev_hash`; detects
   retroactive edit.
2. **Periodic signed checkpoint**: operator-held key signs the
   latest row_hash every N rows; defeats post-hoc rewriting.
3. **Per-row signature** (optional, heavier), each row signed
   individually.

For Pryv: (1) + (2) is the right pairing.

## Precondition: per-core monotonic time

The chain reconstructs **per-core only** because Pryv's data plane
is core-affine, each user's audit lives on exactly one core
(see `context/core-affinity-architecture.md`). Cross-core
audit-row ordering is not meaningful by design, so the chain
requires *per-core* monotonic time, not cluster-wide clock
agreement. Operator NTP keeps each core's clock well-behaved;
the planned `CLOCK-SKEW-CLUSTER-CHECKS` proposal
(`proposals/clock-skew-cluster-checks.md`) adds bootstrap-time
+ pre-cert-load skew detection on top, useful pre-flight, not
a hard prerequisite for the chain to verify (the hash links carry
correctness; `time` is metadata).

## Affected matrix rows (today's framing → after shipping)

| Scope | Row | Today | After shipping |
|---|---|---|---|
| hipaa-security | 164.312(b) | Implemented \| High | unchanged; cite the chain primitive |
| hipaa-security | 164.312(c)(1) | F: Primitive \| Med | F: Primitive \| High |
| hipaa-security | 164.312(c)(2) | F: Evidence \| Low | F: Evidence \| Med |
| iso-27001 | A.8.15 | Implemented \| High | unchanged; cite chain |
| iso-27001 | A.5.24 | F: Evidence \| Med | F: Evidence \| High |
| gdpr | Art.30 | Implemented \| High | unchanged; register robustness improves |
| hipaa-breach | 164.414 | F: Evidence \| Med | F: Evidence \| High |
| pipeda | s.10.1 | F: Evidence \| Med | unchanged; chain improves RROSH evidence |

## Rows currently affected (matrix prose to update)

The "voluntarily missing" framing should appear today in the
`detail` of the strongest evidence-chain rows so an auditor reading
the matrix is not surprised. The current matrix is silent on the
tamper-resistance question; rows updated alongside this proposal:

- `hipaa-security.164.312(c)(2)`: already mentions
  "Tamper detection beyond this … is on the implementer or an
  extension", extended to cite this backlog item.
- `iso-27001.A.8.15`: note operator's filesystem-hardening + this
  proposal as future direction.

## Related

- Upstream backlog (archived at ship): `_plans/_archives/117-audit-log-chaining-done.md`
- Sibling proposal: `proposals/e2e-encryption.md` (also a future
  primitive that strengthens the deliberate-infrastructure-only
  posture).
- Sibling proposal:
  `proposals/aliases-as-pseudonymization-primitive.md`.
