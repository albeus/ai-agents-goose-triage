## Service, impact and scope

- Primary service: checkout-api (E1, 2026-12-17 10:03 UTC; E2, 2026-12-17 10:12 UTC).
- Related components named: checkout-worker (E3, 2026-12-17 10:13 UTC); inventory, via a lookup span in trace t17 (E4, 2026-12-17 10:15 UTC) and an inventory dashboard (E6, 2026-12-17 10:18 UTC).
- The case is labeled a synthetic exercise (case header, 2026-12-17).
- Release 42 of checkout-api began rolling out in east at 10:03 UTC (E1, 2026-12-17 10:03 UTC).
- Release 41 of checkout-api remained active in east (E1, 2026-12-17 10:03 UTC).
- East checkout-api timeout rate rose from a stated 0.2% to 8%, reported at 10:12 UTC; the measurement window for these rates was not stated (E2, 2026-12-17 10:12 UTC).
- West checkout-api timeout rate stayed near 0.2% (E2, 2026-12-17 10:12 UTC) — explicitly unaffected scope per E2.
- East checkout-api timeout rate for release 41: 7.8% of 1000 requests over the three minutes preceding the 10:16 UTC report (E5, 2026-12-17 10:16 UTC).
- East checkout-api timeout rate for release 42: 8.2% of 1000 requests over the same three-minute window (E5, 2026-12-17 10:16 UTC).
- East checkout-api trace t17: total request duration 3000 ms (E4, 2026-12-17 10:15 UTC).
- Trace t17 inventory lookup duration: 2920 ms (E4, 2026-12-17 10:15 UTC).
- Trace t17 outcome: deadline exceeded (E4, 2026-12-17 10:15 UTC).
- Trace sample size: one trace only (E4, 2026-12-17 10:15 UTC).
- checkout-worker queue depth: 12 at 10:13 UTC (E3, 2026-12-17 10:13 UTC).
- Stated normal range for checkout-worker queue depth: 0–25 (E3, 2026-12-17 10:13 UTC).
- Inventory dashboard status: green, observed 10:18 UTC; last successful refresh 09:55 UTC (E6, 2026-12-17 10:18 UTC).
- Customer count for the impact: not available (E2, 2026-12-17 10:12 UTC).
- Unobserved scope (no data supplied): customer/user counts; regions other than east and west; services other than checkout-api, checkout-worker, and the inventory dashboard; west per-release breakdown; release 42 rollout share of traffic; inventory service health measured between 09:55 and 10:20 UTC.

## Timeline

All times UTC, 17 December 2026 (case header). Ordered by event time.

- 2026-12-17 09:55 UTC — last successful refresh of the inventory dashboard (E6; observed at 2026-12-17 10:18 UTC).
- 2026-12-17 10:03 UTC — checkout-api release 42 rollout begins in east; release 41 remains active (E1).
- 2026-12-17 10:12 UTC — east checkout-api timeouts reported risen from 0.2% to 8%; west reported near 0.2% (E2).
- 2026-12-17 10:13 UTC — checkout-worker queue depth 12; stated normal range 0–25 (E3).
- 2026-12-17 10:15 UTC — east checkout-api trace t17 recorded: request 3000 ms, inventory lookup 2920 ms, deadline exceeded; one trace sampled (E4).
- 2026-12-17 10:16 UTC — east per-release timeout rates reported for the previous three minutes (measurement window ≈10:13–10:16 UTC): release 41 7.8% of 1000 requests; release 42 8.2% of 1000 requests (E5). Reporting time and measurement window are distinct.
- 2026-12-17 10:18 UTC — inventory dashboard observed green, with data as of 09:55 UTC (E6). Observation time and data time are distinct.
- Case cutoff: 2026-12-17 10:20 UTC (case header). No observations after 10:18 UTC are supplied.

Unordered group: none — all supplied event times are known and comparable (all UTC, all 2026-12-17).

## Freshness and conflicts

- Stated cutoff: 2026-12-17 10:20 UTC (case header). Observations E1–E6 (event times 09:55–10:18 UTC) all fall within the cutoff.
- Stale record: the inventory dashboard green status is based on data last refreshed 2026-12-17 09:55 UTC (E6, observed 10:18 UTC). That refresh predates the reported east timeout rise at 10:12 UTC (E2) by 17 minutes and the observation itself by 23 minutes; the green status is not treated as current for the 10:12–10:20 UTC window.
- E5 rates were reported at 10:16 UTC for a window of the previous three minutes (≈10:13–10:16 UTC); reporting time and measurement window are kept distinct (E5).
- E4 comprises a single sampled trace with no stated sampling window; its representativeness is unknown (E4, 2026-12-17 10:15 UTC).
- No staleness indicators are supplied for E1–E5; no freshness rules are stated in the case beyond the cutoff.
- Monitoring scope is not stated for any source (metrics, trace sampling, dashboard coverage); none is assumed.
- Conflicts: none established among the supplied observations.
  - E6 (inventory green, data as of 09:55 UTC) vs E4 (inventory lookup 2920 ms at 10:15 UTC): comparability cannot be established — the dashboard data predates the trace by 20 minutes, so the observations cover different times; no conflict is established.
  - E2 (east 8% at 10:12 UTC) vs E5 (7.8% and 8.2% over ≈10:13–10:16 UTC): different measurement windows; the supplied numbers are not incompatible; no conflict established.
  - E1 (rollout began 10:03 UTC) vs E2 (rise reported 10:12 UTC): no incompatibility established from the supplied evidence.

## Unknowns

- Customer/user impact count: unknown — E2 states no customer count is available (E2, 2026-12-17 10:12 UTC).
- East request volume beyond the two 1000-request denominators in E5's three-minute window: unknown.
- West per-release timeout rates: unknown — E2 reports west only in aggregate.
- West rollout status for release 42: unknown — E1 describes the rollout in east only.
- Release 42 rollout share of east traffic at any point: unknown.
- Inventory service health during 2026-12-17 09:55–10:20 UTC: unknown — only a dashboard refreshed at 09:55 UTC (E6) and a single trace span at 10:15 UTC (E4) are supplied.
- checkout-worker state after the single 10:13 UTC reading: unknown (E3).
- Root cause: unknown — the case contains no causal determination; none is inferred here.
- Which procedure applies: unknown — no procedure, runbook, or playbook is referenced in the case.
- Useful historical comparison: unknown — no historical incident data is supplied; the only stated baselines are the 0.2% timeout level (E2) and the 0–25 queue-depth normal range (E3).
- What the next engineer should check first: not determinable from the supplied case — no prioritization criteria or next-step guidance is included; this record does not rank checks or hypotheses.
- Events between 10:18 UTC and the 10:20 UTC cutoff: unknown — no observations supplied.
- Verification beyond E1–E6: not possible — the case states "No live access" (case header).
