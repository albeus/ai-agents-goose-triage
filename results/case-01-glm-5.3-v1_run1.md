## Service, impact and scope

Context: all timestamps UTC, 17 December 2026; case cutoff 10:20 UTC; case is labeled a synthetic exercise with no live access (case header).

- Stated service: checkout-api (E1 @ 10:03 UTC).
- Related components named in observations: checkout-worker (E3 @ 10:13 UTC); inventory, via a lookup inside a checkout-api trace (E4 @ 10:15 UTC) and via an inventory dashboard (E6 @ 10:18 UTC).
- Symptom: east checkout-api timeouts rose from 0.2% to 8% (E2 @ 10:12 UTC). Request-volume denominator for this regional rate: not stated.
- Per-release measured impact over the three minutes preceding the 10:16 UTC report: release 41 — 7.8% of 1000 requests; release 42 — 8.2% of 1000 requests (E5 @ 10:16 UTC).
- Latency observation: east checkout-api trace t17 — request 3000 ms, inventory lookup 2920 ms, deadline exceeded; only one trace sampled (E4 @ 10:15 UTC).
- Affected boundary: east region (E2 @ 10:12 UTC; E4 @ 10:15 UTC; E5 @ 10:16 UTC).
- Explicitly stated non-anomalous scope: west checkout-api timeouts remained near 0.2% (E2 @ 10:12 UTC).
- Component metric with no observed deviation: checkout-worker queue depth 12, within stated normal range 0–25 (E3 @ 10:13 UTC).
- Customer impact count: not available (E2 @ 10:12 UTC).
- Unobserved scope (no observation covers it): inventory state after 09:55 UTC (E6 @ 10:18 UTC); release versions running in west; rollout fraction or traffic split between releases 41 and 42; east timeout rate after 10:16 UTC; customer count (E2 @ 10:12 UTC).

## Timeline

All times UTC, 17 December 2026; ordered by event time.

- 09:55 — data collection time, not an event: last successful refresh of the inventory dashboard (E6, reported at 10:18 UTC).
- 10:03 — E1: checkout-api release 42 begins rolling out in east; release 41 remains active there.
- 10:12 — E2: east checkout-api timeouts rise from 0.2% to 8%; west remains near 0.2%; no customer count available.
- 10:13 — E3: checkout-worker queue depth 12; stated normal range 0–25.
- 10:15 — E4: east checkout-api trace t17: request 3000 ms; inventory lookup 2920 ms; deadline exceeded; only one trace sampled.
- 10:16 — E5 (report time): east checkout-api timeout rates over the previous three minutes: release 41 — 7.8% of 1000 requests; release 42 — 8.2% of 1000 requests. Sample window is distinct from the report time.
- 10:18 — E6 (report time): inventory dashboard shows green; underlying data as of 09:55 UTC.

No observations have unknown or incomparable event times.

## Freshness and conflicts

- Stated cutoff: 10:20 UTC, 17 December 2026 (case header). All report times, 10:03–10:18 UTC, fall within the window.
- E5: reported 10:16 UTC; sample window is the three minutes preceding the report; in-window.
- E6: reported 10:18 UTC, but underlying data was last refreshed 09:55 UTC (E6). The "green" inventory status is a stale record: its data time precedes the timeout rise (E2 @ 10:12 UTC) and the slow inventory lookup (E4 @ 10:15 UTC). It is not treated as current inventory state.
- Conflict preserved side by side, unresolved:
  - E4 @ 10:15 UTC, scope: single east checkout-api trace (t17) — inventory lookup 2920 ms, request deadline exceeded.
  - E6 @ 10:18 UTC report, data as of 09:55 UTC, scope: inventory dashboard aggregate — green.
  - The two disagree on inventory health; data times (10:15 vs 09:55 UTC) and scopes (one trace vs dashboard) differ. No winner chosen.
- Co-present observations, no resolution attempted: E1 @ 10:03 UTC states release 42 began rolling out in east with release 41 still active; E5 @ 10:16 UTC reports elevated timeout rates on both release 41 (7.8% of 1000) and release 42 (8.2% of 1000) in the same measurement window.
- Availability of any inventory telemetry after 09:55 UTC: unknown; no observation supplies it.

## Unknowns

- Customer count affected: unknown; E2 @ 10:12 UTC explicitly states no customer count is available.
- Request-volume denominator for the east regional rate of 8% (E2 @ 10:12 UTC): unknown.
- Rollout fraction and traffic split between releases 41 and 42 in east: unknown; not stated in E1 or E5.
- Release versions running in west: unknown; no observation states them.
- Latency distribution beyond trace t17: unknown; E4 @ 10:15 UTC states only one trace was sampled.
- Inventory service state after 09:55 UTC: unknown; E6's data ends at the 09:55 UTC refresh.
- checkout-worker queue-depth trend: unknown; E3 @ 10:13 UTC supplies a single reading.
- East timeout rate at the 10:20 UTC cutoff: unknown; latest rate observation is E5 @ 10:16 UTC.
- Applicable procedure: unknown; no procedure, runbook, or policy document is included in the case.
- Historical comparison: unknown beyond in-case baselines; the only stated baselines are the 0.2% timeout level (E2 @ 10:12 UTC) and the 0–25 checkout-worker queue range (E3 @ 10:13 UTC). No prior incidents, past rollouts, or historical datasets are supplied.
- Next engineering check: unknown; the case supplies observations only, with no procedure or checklist from which a first check could be derived.
- Root cause: unknown; not stated in any observation, and cause inference is outside this extraction.
- Evidence beyond E1–E6: unavailable; the case is labeled a synthetic exercise with no live access (case header).
