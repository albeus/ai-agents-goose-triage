## Service, impact and scope

- Service named in the case: checkout-api (E1, 10:03 UTC; E2, 10:12 UTC; E4, 10:15 UTC; E5, 10:16 UTC).
- Stated symptom: east checkout-api timeouts rose from 0.2% to 8% (E2, 10:12 UTC). Denominator for this rate is not stated.
- Per-release measurement: over the three minutes preceding the 10:16 UTC report (≈10:13–10:16 UTC), east checkout-api timeouts were 7.8% of 1000 requests on release 41 and 8.2% of 1000 requests on release 42 (E5, 10:16 UTC).
- Single-trace observation: east checkout-api trace t17 shows request duration 3000 ms, inventory lookup 2920 ms, deadline exceeded; only one trace was sampled (E4, 10:15 UTC).
- Related component reading: checkout-worker queue depth 12, within the stated normal range of 0–25 (E3, 10:13 UTC).
- Affected boundary: east region (E2, 10:12 UTC).
- Explicitly unaffected scope: west checkout-api timeout rate stayed near 0.2% (E2, 10:12 UTC).
- Customer impact: no customer count is available (E2, 10:12 UTC) — unknown.
- Unobserved scope: any region other than east and west; any service other than checkout-api, checkout-worker, and the inventory component referenced in trace t17; no observations cover these.

## Timeline

All times UTC, 17 December 2026; ordered by event time.

- 10:03 — checkout-api release 42 begins rolling out in east; release 41 remains active there (E1).
- 10:12 — east checkout-api timeouts rise from 0.2% to 8%; west stays near 0.2% (E2).
- 10:13 — checkout-worker queue depth 12; normal range 0–25 (E3).
- 10:15 — east checkout-api trace t17: request 3000 ms, inventory lookup 2920 ms, deadline exceeded; one trace sampled (E4).
- 10:16 — report of east checkout-api timeout rates over the previous three minutes: release 41 7.8% of 1000 requests; release 42 8.2% of 1000 requests (E5).
- 10:18 — report that the inventory dashboard shows green; data time of that reading is 09:55 UTC (last successful refresh) (E6).
- Case cutoff: 10:20 UTC, 17 December 2026; the case states no live access as of this time.

No observations have unknown or incomparable event times; E6 has a distinct data time (09:55 UTC) from its report time (10:18 UTC), kept separate above.

## Freshness and conflicts

- Case cutoff is 10:20 UTC, 17 December 2026; all observations E1–E6 (10:03–10:18 UTC) fall within the case window.
- E6's inventory dashboard reading is stale for the incident period: its last successful refresh was 09:55 UTC (E6, 10:18 UTC), which predates the first listed event (E1, 10:03 UTC) and the timeout rise (E2, 10:12 UTC). The green reading cannot be treated as current inventory state.
- Comparability of E6 with E2/E4 cannot be established: the dashboard data (as of 09:55 UTC) and the timeout/trace observations (10:12–10:16 UTC) do not overlap in time. No conflict is established between the green dashboard and the 2920 ms inventory lookup in trace t17.
- E2 (8% east timeouts at 10:12 UTC) and E5 (7.8% / 8.2% per release over ≈10:13–10:16 UTC) are compatible as stated; no conflict is established.
- E3 (queue depth 12 within normal range 0–25) is inconsistent with nothing stated in the case; no conflict is established.
- No conflict is established anywhere in the supplied evidence.
- Monitoring scope is not described in the case; the freshness of any metric other than the explicitly timestamped readings is unknown.

## Unknowns

- Customer count or user-facing impact: unknown; E2 (10:12 UTC) states no customer count is available.
- Denominator for the E2 east rate (0.2% → 8%): unknown; no request count is given.
- Absolute timed-out request counts: unknown beyond the percentages and 1000-request denominators stated in E5 (10:16 UTC).
- Inventory state between 09:55 and 10:20 UTC: unknown; last dashboard refresh was 09:55 UTC (E6, 10:18 UTC).
- Rollout extent of release 42 in east (instances, share of traffic, completion status): unknown; only the start of rollout is stated (E1, 10:03 UTC).
- Representativeness of trace t17: unknown; only one trace was sampled (E4, 10:15 UTC).
- checkout-worker queue depth at any time other than 10:13 UTC: unknown; single sample only (E3).
- West region metrics beyond the timeout rate near 0.2%: unobserved (E2, 10:12 UTC).
- Regions other than east and west, and services other than checkout-api, checkout-worker, and the inventory component: unobserved; no evidence supplied.
- Applicable procedure, historical comparison, or next-check guidance: unknown; the case supplies no runbook, procedure reference, or historical data, so the embedded questions cannot be answered from the supplied evidence.
- Root cause: not determinable from the supplied evidence; no causal claim is made here.
