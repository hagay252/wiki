---
decided_by:
  - "[[dana]]"
changes_metric:
  - "[[net_revenue]]"
supersedes:
  - "[[net_revenue_2025]]"
documented_in:
  - "[[2026-06-30-revenue-sync]]"
  - "[[2026-07-02-sync]]"
  - "[[semantic_layer]]"
mentions:
  - "[[finance_export]]"
  - "[[omar]]"
---
# Exclude refunds from net_revenue

- **Decision date:** 2026-06-30, at the revenue sync ([[dana|Dana]] and [[omar|Omar]] present)
- **Date recorded:** 2026-12-28
- **Effective:** Q3 2026, per the 2026-06-30 and 2026-07-02 syncs
- **Decided by:** [[dana|Dana]], per the original version of this note; the sync notes do not name one decision-maker

Refunds are excluded from [[net_revenue]]: refunded amounts do not count as revenue.

This supersedes the [[net_revenue_2025|2025 net_revenue definition]], as [[dana|Dana]] confirmed on 2026-07-02.

**Reason:** refunds were inflating EMEA numbers.

**Follow-ups**

- Done, reported 2026-07-02: [[omar|Omar]] documented the new rule in the [[semantic_layer|semantic layer]].
- [[dana|Dana]] owns the [[finance_export|finance export]], the source of truth for EMEA.

**Open question:** do we backfill Q1-Q2?
