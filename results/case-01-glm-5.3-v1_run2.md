## Service, impact and scope

- Case frame: synthetic exercise; all times UTC, 17 December 2026; case cutoff "as of 10:20"; no live access (case header, 17 Dec 2026, UTC).
- Stated service: checkout-api; case title "Checkout timeouts" (case header, 17 Dec 2026, UTC).
- Symptom: east checkout-api timeouts rose from 0.2% to 8% (E2, 10:12 UTC, 17 Dec 2026); window and denominator for these percentages are not stated.
- Per-release measurement: over the previous three minutes, east checkout-api timeouts were 7.8% of 1000 requests on release 41 and 8.2% of 1000 requests on release 42 (E5, 10:16 UTC, 17 Dec 2026).
- Trace-level symptom: east checkout-api trace t17 shows request 3000 ms, inventory lookup 2920 ms, deadline exceeded; only one trace sampled (E4, 10:15 UTC, 17 Dec 2026).
- Related-component observation: checkout-worker queue depth 12, within stated normal range 0–25 (E3, 10:13 UTC, 17 Dec 2026).
- Affected boundary: east region, checkout-api (E2, 10:12 UTC; E4, 10:15 UTC; E5, 10:16 UTC, 17 Dec 2026).
- Change boundary: checkout-api release 42 began rolling out in east, with release 41 remaining active in east (E1, 10:03 UTC, 17 Dec 2026).
- Explicitly unaffected scope: west checkout-api timeouts stayed near 0.2% (E2, 10:12 UTC, 17 Dec 2026).
- Measured customer impact: none; "No customer count is available" (E2, 10:12 UTC, 17 Dec 2026) — unknown.
- Unobserved scope: west per-release rates, west traces, west release versions, inventory status during the incident window, any region beyond east/west, any service beyond checkout-api, checkout-worker, and the inventory dashboard — not supplied; unknown.

## Timeline

All times UTC, 17 December 2026 (case header). Ordered by event time:

1. 10:03 (E1): checkout-api release 42 begins rolling out in east; release 41 remains active in east.
2. 10:12 (E2): east checkout-api timeouts rise from 0.2% to 8%; west stays near 0.2%; no customer count available.
3. 10:13 (E3): checkout-worker queue depth 12; normal range 0–25.
4. 10:15 (E4): east checkout-api trace t17: request 3000 ms, inventory lookup 2920 ms, deadline exceeded; only one trace sampled.
5. 10:16 (E5): east checkout-api timeout rates over the previous three minutes (sample window ≈10:13–10:16; reporting time 10:16, distinct from window): release 41: 7.8% of 1000 requests; release 42: 8.2% of 1000 requests.
6. 10:18 (E6): inventory dashboard reported green; last successful data refresh 09:55 (data time distinct from reporting time).

Case cutoff: 10:20 UTC, 17 Dec 2026 (case header). No observations have unknown or incomparable times; no unordered group.

## Freshness and conflicts

- Stated case cutoff is 10:20 UTC, 17 Dec 2026 (case header); all six observations (10:03–10:18 UTC) fall within the window; no out-of-window records.
- E6 is stale: its "green" status reflects data last successfully refreshed 09:55 UTC (E6, reported 10:18 UTC, 17 Dec 2026), which predates the timeout rise (E2, 10:12 UTC) and the trace (E4, 10:15 UTC); it cannot be treated as inventory status during the incident window, which is unknown.
- Conflict preserved side by side, no winner chosen: E4 (10:15 UTC, east trace t17, inventory lookup 2920 ms, deadline exceeded) vs E6 (reported 10:18 UTC, data as of 09:55 UTC, inventory dashboard green); the two cover different data times.
- Difference preserved side by side, no winner chosen: E2 (10:12 UTC, east aggregate rate 8%, window/denominator unstated) vs E5 (10:16 UTC, per-release rates over the prior three minutes: 7.8% of 1000 on release 41, 8.2% of 1000 on release 42); different windows and granularity.
- E1 (10:03 UTC, release 42 rollout begins in east, release 41 active) and E5 (10:16 UTC, both releases elevated at 7.8% and 8.2%) are preserved side by side; no causal relationship is asserted or evaluated.
- E4 is a single sampled trace (E4, 10:15 UTC); stated sample size is one.
- For E1–E4, collection and reporting times are not separately supplied; only event times are stated, and finer freshness granularity is unknown.

## Unknowns

- Customer impact count: explicitly unavailable (E2, 10:12 UTC, 17 Dec 2026). Unknown.
- Denominator and window for E2's 0.2% and 8% figures: not stated. Unknown.
- Inventory service status after 09:55 UTC: no current data supplied (E6, data as of 09:55 UTC). Unknown.
- Cause of the east timeout rise: not stated in the case. Unknown; not inferred.
- Which procedure applies: no procedure or runbook is included in the supplied case. Unknown.
- Useful historical comparison: no historical data or prior-incident reference is included in the supplied case. Unknown.
- What the next engineer should check first: no next-step directive is included in the supplied case; recommending one is outside this record. Unknown.
- West region detail beyond the aggregate rate (per-release rates, traces, versions): not supplied. Unknown.
- checkout-worker trend: only one queue-depth sample (E3, 10:13 UTC). Unknown.
- Release 42 rollout percentage or traffic share in east: not stated (E1). Unknown.
- Trace evidence beyond t17: only one trace sampled (E4, 10:15 UTC). Unknown.
- SLA, error-budget, or revenue impact: not stated. Unknown.
- Live verification: not possible; the case states "No live access" (case header, 17 Dec 2026, UTC).
