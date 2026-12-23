# Changelog

## [Unreleased]

### Security

- **Dependencies** (2026-12-11): js-yaml `^4.3.2` (4.3.3 installed), and lockfile updates for fast-uri,
  brace-expansion (root) and nanoid, postcss, source-map-js, undici, fast-uri, brace-expansion, js-yaml (`wab/`).
  Fixes the open advisories; no output change.

### Changed

- **Pryv snapshot re-synced, 2026-12-23** (`c90cd3b` → `bba7f0c`, then `1618c3d`): Pryv's Swiss FADP scope
  renumbered against SR 235.1, and its row updates up to open-pryv.io 2.0.0-rc.111; suggested `clientData` keys
  renamed upstream (`transfer_basis`, `lawful_basis`, `hipaa_permission`), followed in the implementer FAQ. HDS swiss-nlpd rows re-pointed to the Pryv row of
  the same article; three planned items (SOC 2 PI1.5, HIPAA 164.308(a)(8) and 164.308(a)(5)(ii)(C)) no longer call
  shipped upstream work "queued". No HDS coverage changed.
- **GDPR Art.17, 2026-12-23**: the replicated erasure ledger is in place on every core and corroborates the per-core
  erasure log; its planned item is retired and the residual narrows to losing every core at once.
- **Content refresh 2026-12-22** (compliance-internal change instructions of 2026-10-09 to 2026-12-22): HIPAA
  Security 164.312(d) and 164.312(a)(2)(ii) corrected (MFA enforcement still pending on two surfaces; emergency
  console grant held by the Security Deputy and incomplete on one provider); GDPR transfer basis for the US hosting
  layer is the Data Privacy Framework (Art.44 to Art.46); Art.17 erasure evidence and restore replay; HDS's own
  explicit health-data consent for the vault (GDPR Art.7, Art.9, nLPD Art.6, SOC 2 P3.2); Swiss hosting region
  evidenced by third-party attestations; Swiss nLPD article numbers corrected against SR 235.1; new citations
  (vulnerability-management procedure, data-source agreements register, US-region transfer record); approval flags
  and scope statements refreshed from the cited documents' current state.
- Lint toolchain: eslint 10 and neostandard 0.14.1 (dev only, no code change).
- **Licence: BSD-3-Clause → PolyForm Shield 1.0.0** (2026-11-20, plan 132): use, copy and adapt for any purpose
  except to provide a hosting and sharing platform for health data that competes with Health Data Safe;
  implementers, integrators and consultants are explicitly allowed (`NOTICE`). Agreements drawn up from `templates/`
  need not carry the licence notice. Copies obtained before 2026-11-20 keep BSD-3-Clause; `vendor/pryv/` stays
  BSD-3-Clause (© Pryv).
