# Proposal: platform trail retention, pruning and export

**Status: shipped in open-pryv.io 2.0.0-rc.99** (tag on `896d4a86`, 2026-12-04;
phases 1 and 2, open-pryv.io master `6bd4584e` and `1f8d4417`). The six chips
are discharged; what is left is the chaining residual (tamper evidence of the
online trail, the `AUDIT-LOG-CHAINING` chips) and the `exportRef` of a removal
that several exports cover. Mirror of the workspace backlog item
`COMPLIANCE-PLATFORM-TRAIL-RETENTION` (matrix slug `platform-trail-retention`).
Chips added 2026-12-03 (`UPDATE-TRIGGERS.md` Section A
`PLATFORM-TRAIL-RETENTION`). Tracked publicly in
https://github.com/pryv/open-pryv.io/issues/179 (v2 board card:
https://github.com/orgs/pryv/projects/5?pane=issue&itemId=327450157&issue=pryv%7Copen-pryv.io%7C179),
the `tracking_url` of every chip.

## The gap it closes

From open-pryv.io 2.0.0-rc.92 each core keeps a **platform trail**: the
records of the administration acts done or refused on it (reserved audit id
`platform-trail`), on both audit engines. Like every audit trail it had no
retention: it grew without bound, and the only way to bound it was to delete
rows by hand in the audit storage, unrecorded. Two consequences:

- **Storage limitation (GDPR Art.5(1)(e), Art.25).** The trail holds personal
  data (administrators' account ids, accounts by id and keyed username hash,
  the IP addresses of public calls an operator opts in) with no period the
  operator could set or state.
- **Retention policy for logs (ISO 27001 A.8.15, HIPAA 164.316(b)(2)(i)).**
  An operator with a written log retention (or a six-year documentation
  duty) had no way to apply it through the product, nor a supported export
  to archive the trail before deleting.

## What phase 1 ships (on the branch)

- **`audit.platformTrail.retentionDays`**, per core, in the configuration
  files only (refused by `/system/admin/platform-config`, so an administrator
  session cannot shorten the record of its own acts). `null` (the default)
  keeps; otherwise a whole number of days from 30 to 36500. The boot and
  `bin/check-config.js` refuse `0` and any value outside the range; they warn
  under 365 days, and when the trail keeps public calls with no period
  `[PTRC1]`..`[PTRC5]`.
- **A daily pass per core** (the designated API worker, after each account
  auto-deletion sweep, at most once a day through an expiring key of the
  platform store): removes the records older than the period, oldest first,
  at most 50,000 per pass (a larger backlog goes over the next sweeps).
  Off at `null`, with audit off, or with a storage that does not keep the
  trail `[PTRT1]`, `[PTRT6]`, `[PTRT8]`.
- **Record first, then cut.** Before removing anything the pass writes
  `admin.platformTrail.pruned` in the trail (subject `system`; the period,
  the cut-off, how many, the first and last record removed, `capped`;
  `exportRef` and `anchor` reserved, `null`), also to syslog when on. When
  that record cannot be written (storage failure, or audit filters that
  would drop it), nothing is removed `[PTRT2]`..`[PTRT5]`. Accounts' own
  trails are never touched `[PTRT9]`.
- **Prefix-only engine contract.** Two optional audit storage methods
  (`pruneRange`, `pruneThrough`) read and remove a contiguous oldest prefix
  in the order (time, id), never a selection; both engines, conformance
  `[ATRP1]`..`[ATRP6]` (in the storage interface conformance suite).
- **`bin/admin.js audit export --out <file> [--since] [--until]`**: the
  trail or a time range of it as JSON Lines, oldest first, the same bytes on
  either engine; `<file>.manifest.json` with format
  `pryv-platform-trail-export/1`, core id, server version, range, count,
  first and last record, SHA-256, the name-hash key ids, and reserved
  `signature`, `keyId`, `chain`. Files mode 0600, never overwritten. The
  export is recorded in the trail (`admin.cli.trail.exported`: range, count,
  digest, never the path) and refused when that record cannot be written
  `[PTRE1]`..`[PTRE8]`.
- Documentation: the server's INSTALL guide and change log, the developer
  site's "Administration audit trail" (recommended periods: 2190 days for a
  HIPAA-regulated core or when unsure, 1095 otherwise, a written reason under
  365).

## What phase 2 adds

- **`audit.platformTrail.pruneOnlyExported`** (per core, configuration files
  only, `false` by default): a removal goes no further than the range the
  recorded exports cover without a gap from the oldest record, and never past
  the retention; with no such export, or when the export records cannot be
  read, nothing is removed. The removal record carries `pruneOnlyExported` and
  `exportedUntil` `[PTRW1]`..`[PTRW7]`; configuration refusals and advisories
  `[PTRC7]`..`[PTRC9]`.
- **`bin/admin.js audit prune --before <when> --dry-run | --yes`**: a removal
  by hand under the rules of the pass (oldest prefix, 50,000 per run, record
  written and read back first with `trigger: 'cli'` and the OS user, the
  watermark honoured); refused later than the retention allows (30 days ago
  with no retention), when its record cannot be written, and while another
  removal of the core runs `[PTRP1]`..`[PTRP8]`, `[PTRT15]`, `[PTRT16]`.
- Dates of the `audit` commands are read strictly (a zone-less date-time,
  trailing text or an impossible day is refused) `[PTRP8]`, `[PTRE12]`.

## Affected matrix rows

| Scope | Row | Today | After shipping |
|---|---|---|---|
| iso-27001 | A.8.15 | Implemented \| High | unchanged tier; retention per policy is a setting; removals recorded; export with a witnessed digest |
| hipaa-security | 164.312(b) | Implemented \| High | unchanged; pruning opt-in and recorded |
| hipaa-security | 164.316(b)(2)(i) | Facilitated (storage) \| Low | unchanged tier; six-year retention configurable and recommended; archive path |
| gdpr | Art.5 | Implemented \| High | unchanged tier; §1(e) adds the platform trail as a configurable retention |
| gdpr | Art.25 | Facilitated (infrastructure) \| High | unchanged; default deliberately "keep", with advisories |
| gdpr | Art.30 | Implemented \| High | unchanged; the register entry of the platform trail names a configured period |

No tier shift: the period, the archive and the decision stay the operator's.

## Residuals (stated in the rows)

1. No tamper evidence of the online trail yet: whoever has storage access can
   delete rows, the removal record included. Mitigations: syslog forwarding
   and the export digest; closed by the chained audit log
   (`proposals/audit-log-chaining.md`). The removal is always an oldest
   prefix and the record reserves an `anchor`, so a future chain stays
   verifiable across a cut.
2. One period for the whole trail: opted-in public calls (with IP addresses)
   live as long as the administration acts.
3. By default the server does not check that an export exists before it
   prunes; `pruneOnlyExported` does. It shows that an export was recorded,
   not that the archive is still kept.
4. With SQLite audit storage the trail's file does not shrink after a
   removal (`VACUUM` with the core stopped).
5. Accounts' own audit trails still have no retention. Update
   2026-12-16: they get their own opt-in retention,
   `audit.accountTrails.retentionDays`, in open-pryv.io 2.0.0-rc.109 (issue https://github.com/pryv/open-pryv.io/issues/185;
   no chip was queued; walked in `UPDATE-TRIGGERS.md`, Section A,
   "Accounts' audit trails: opt-in retention").
6. `audit prune` is a deletion path that exists with no key set, for whoever
   has shell access as the server's user. It applies the configuration it is
   started with, so a configured retention can be lowered to the 30-day floor
   and the watermark turned off for one run; never a record younger than 30
   days, only an oldest prefix, never without its record first.

## At release

1. At the merge to open-pryv.io master: record the merge SHA, add
   `audit.platformTrail.retentionDays` (and `pruneOnlyExported` where the
   row cites it) to the rows' `config_keys:` and the
   `PTRC`, `PTRT`, `PTRE`, `PTRW`, `PTRP` codes to their `tests:` (`ATRP` stays in prose: the
   validator does not read the storage interface suites), run
   `npm run validate`.
2. At the tagged release: discharge the six chips, rewrite each "Planned"
   paragraph as shipped with the version, add
   `customer-resources/admin-audit.md` to `docs:` where missing, and set this
   file's status to shipped.
3. If the work does not ship: remove the chips and the "Planned" paragraphs.
