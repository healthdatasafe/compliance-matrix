---
scope_id: swiss-nlpd
title: Swiss Federal Act on Data Protection (revised FADP / nLPD)
short: Swiss nLPD / revFADP
type: regulation
jurisdiction: Switzerland (extraterritorial via Art. 3 for processing affecting CH)
version: SR 235.1 (revFADP / nLPD)
version_date: 2023-09-01 (entry into force)
canonical_url_en: https://www.fedlex.admin.ch/eli/cc/2022/491/en
canonical_url_de: https://www.fedlex.admin.ch/eli/cc/2022/491/de
canonical_url_fr: https://www.fedlex.admin.ch/eli/cc/2022/491/fr
ordinance_url_en: https://www.fedlex.admin.ch/eli/cc/2022/568/en
license: Swiss federal — free reuse with source attribution
structure:
  articles: 74 + Art. 44a, 47a, 72a (revFADP) + Data Protection Ordinance (DPO, SR 235.11)
matrix_language: EN (Swiss official languages DE/FR/IT also available)
---

# Swiss nLPD / revFADP — canonical reference

## Use in matrix

- Map at **article level**. Ref format: `swiss-nlpd.Art.<n>`.
- Many articles parallel GDPR — schema uses `derives_from: gdpr.Art.X` to
  avoid duplicating evidence; cell-level overrides where Swiss law diverges.

## Key articles for the matrix (initial expected anchors)

- Art. 5 — Definitions (incl. sensitive personal data — broader than GDPR
  Art. 9 in some categories, e.g., includes social-assistance data)
- Art. 6 — Principles (lawfulness, good faith, proportionality, purpose limit)
- Art. 7 — Data protection by design and by default
- Art. 8 — Data security
- Art. 19-21 — Information / transparency
- Art. 24: Notifications of data security breaches (para. 5bis, forwarding
  to the Federal Office for Cybersecurity, in force since 2025-04-01)
- Art. 22 — Data Protection Impact Assessment (the GDPR-equivalent DPIA;
  corrected 2026-05-19 — initial draft of this reference file misfiled
  the DPIA anchor as Art. 35-36).
- Art. 25 — Right to information (data-subject access right)
- Art. 28 — Right to data portability (right to receive + transfer)
- Art. 30-31: Breaches of personality rights and grounds for justification
  (all personal data, not only sensitive data)
- Art. 32: Legal rights (correction, deletion, prohibition, dispute mark)
- Art. 16-17: Cross-border disclosure: principles and exceptions
  (corrected 2026-12-23: earlier drafts used Art. 34-35, which are the
  legal basis and pilot trials of federal bodies)

Numbering check: rows were verified on 2026-12-23 against the official
text, status 2023-09-01 (Art. 1-74, plus Art. 44a, 47a and 72a inserted by
the FDPIC employment amendment). Later consolidations (status 2025-04-01
and 2025-07-07, the one in force) differ, for the cited articles, only by
Art. 24 para. 5bis. Former-FADP and GDPR numbers do not carry
over: e.g. the duty to inform exceptions are Art. 20, the FDPIC
consultation Art. 23, international treaties Art. 67.

## Notes

- Switzerland is **not** in the EU/EEA — GDPR does not directly apply, but
  most Swiss controllers processing EU data face both regimes.
- Federal Council adequacy: Switzerland has GDPR-adequacy; EU→CH transfers
  unrestricted. CH to EU follows Art. 16 para. 1 FADP (EU/EEA states are on
  the Federal Council's list, DPO Annex 1), not GDPR.

## Related

- [[references/gdpr]] — many articles `derives_from` GDPR equivalents
