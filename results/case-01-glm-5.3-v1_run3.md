## Service, impact and scope

- Case declared a synthetic exercise; all times UTC, 17 December 2026; stated cutoff 10:20 UTC; no live access (case header).
- Primary service named: checkout-api (E1, 10:03 UTC, 17 Dec 2026).
- Related components named: checkout-worker (E3, 10:13 UTC, 17 Dec 2026) and inventory (E4, 10:15 UTC; E6, 10:18 UTC, 17 Dec 2026).
- Stated symptom: east checkout-api timeouts rose from 0.2% to 8% (E2, 10:12 UTC, 17 Dec 2026). Aggregation window for those percentages: not stated.
- West checkout-api timeouts stayed near 0.2% at the same observation (E2, 10:12 UTC, 17 Dec 2026).
- Measured rates, window ≈10:13–10:16 UTC: east release 41 timeouts 7.8% of 1000 requests (E5, reported 10:16 UTC, 17 Dec 2026); east release 42 timeouts 8.2% of 1000 requests (E5, reported 10:16 UTC, 17 Dec 2026).
- Sampled trace: east checkout-api trace t17, request duration 3000 ms (E4, 10:15 UTC, 17 Dec 2026); inventory lookup within that trace 2920 ms (E4, 10:15 UTC, 17 Dec 2026); outcome deadline exceeded (E4, 10:15 UTC, 17 Dec 2026); only one trace sampled (E4, 10:15 UTC, 17 Dec 2026).
- checkout-worker queue depth was 12 (E3, 10:13 UTC, 17 Dec 2026); stated normal range for that queue is 0–25 (E3, 10:13 UTC, 17 Dec 2026).
- Inventory dashboard status was green (E6, 10:18 UTC, 17 Dec 2026); last successful dashboard refresh was 09:55 UTC (E6, 10:18 UTC, 17 Dec 2026).
- Affected customer count: unknown — the case states no customer count is available (E2, 10:12 UTC, 17 Dec 2026).
- Explicitly unaffected scope, as stated: west timeouts near 0.2% (E2, 10:12 UTC, 17 Dec 2026); checkout-worker queue depth 12, within the stated normal range 0–25 (E3, 10:13 UTC, 17 Dec 2026).
- Unobserved scope: regions other than east and west — not mentioned in any observation; customer/user counts — unavailable (E2, 10:12 UTC, 17 Dec 2026); services other than checkout-api, checkout-worker, and inventory — not mentioned; any state after 10:20 UTC — outside the case cutoff (case header).

## Timeline

All event times UTC, 17 December 2026; ordered by event time, not receipt time.

1. 09:55 UTC — inventory dashboard last successful refresh (E6; reported 10:18 UTC, 17 Dec 2026).
2. 10:03 UTC — checkout-api release 42 begins rolling out in east (E1, 10:03 UTC, 17 Dec 2026); release 41 remains active there (E1, 10:03 UTC, 17 Dec 2026).
3. 10:12 UTC — east checkout-api timeouts rise from 0.2% to 8% (E2, 10:12 UTC, 17 Dec 2026); west stays near 0.2% (E2, 10:12 UTC, 17 Dec 2026); no customer count available (E2, 10:12 UTC, 17 Dec 2026).
4. 10:13 UTC — checkout-worker queue depth 12; stated normal range 0–25 (E3, 10:13 UTC, 17 Dec 2026).
5. 10:15 UTC — east checkout-api trace t17: request 3000 ms; inventory lookup 2920 ms; deadline exceeded; only one trace sampled (E4, 10:15 UTC, 17 Dec 2026).
6. Sample window ≈10:13–10:16 UTC, reported 10:16 UTC — east checkout-api timeout rates over the previous three minutes: release 41 7.8% of 1000 requests; release 42 8.2% of 1000 requests (E5, 10:16 UTC, 17 Dec 2026).
7. 10:18 UTC — inventory dashboard shows green; last successful refresh 09:55 UTC (E6, 10:18 UTC, 17 Dec 2026).
8. 10:20 UTC — case cutoff (case header, 17 Dec 2026).

Events with unknown or incomparable times: none — every observation carries a stated event time.

## Freshness and conflicts

- Stated cutoff: 10:20 UTC, 17 December 2026 (case header). Observations E1–E6 (10:03–10:18 UTC) all fall within the window.
- Stale record: the E6 "green" inventory status rests on data last refreshed 09:55 UTC (E6, 10:18 UTC, 17 Dec 2026), which predates the release 42 rollout start (E1, 10:03 UTC, 17 Dec 2026) and the east timeout rise (E2, 10:12 UTC, 17 Dec 2026). It is out-of-date for the incident window and is not treated as current; current inventory health: unknown.
- Conflict preserved side by side, unresolved:
  - E4, 10:15 UTC, 17 Dec 2026: east checkout-api trace t17 shows inventory lookup 2920 ms with deadline exceeded.
  - E6, 10:18 UTC, 17 Dec 2026: inventory dashboard shows green (last refresh 09:55 UTC).
- Distinct windows preserved, not merged: E2 reports the east rise at 10:12 UTC with an unstated aggregation window; E5 reports rates for ≈10:13–10:16 UTC (previous three minutes as of 10:16 UTC, 17 Dec 2026). The E5 window does not cover 10:12 UTC.
- Both releases show elevated east rates in E5 (release 41: 7.8% of 1000; release 42: 8.2% of 1000, E5, 10:16 UTC, 17 Dec 2026), alongside the 10:03 UTC start of the release 42 rollout with release 41 still active (E1, 10:03 UTC, 17 Dec 2026). Presented without ranking or causal resolution.
- E4 is a single sampled trace (E4, 10:15 UTC, 17 Dec 2026); its representativeness is unknown.
- No freshness metadata beyond stated times is supplied for E1, E2, E3, or E5; freshness beyond those timestamps is unknown, though all fall within the cutoff.

## Unknowns

- Which procedure applies: unknown — no procedure, runbook, or playbook is referenced or supplied anywhere in the case; the embedded question on this point has no supporting evidence.
- Useful historical comparison: unknown — no historical incident or prior-release data is supplied; the only baselines stated are the 0.2% timeout level (E2, 10:12 UTC, 17 Dec 2026) and the 0–25 queue-depth normal range (E3, 10:13 UTC, 17 Dec 2026).
- What the next engineer should check first: unknown — the case supplies no next-step evidence, and no recommendation is derivable from the case alone.
- Cause of the east timeout rise: unknown — not stated in any observation.
- Affected customer count: unknown — explicitly unavailable (E2, 10:12 UTC, 17 Dec 2026).
- Aggregation window behind E2's 0.2% → 8% figures: not stated.
- Release 42 rollout progress or fraction in east at cutoff: unknown — only "begins rolling out" is stated (E1, 10:03 UTC, 17 Dec 2026).
- Current inventory service health: unknown — only a stale dashboard reading (last refresh 09:55 UTC, E6, 10:18 UTC, 17 Dec 2026) and one trace (E4, 10:15 UTC, 17 Dec 2026) exist.
- Trace sample size and representativeness: unknown beyond the single trace t17 (E4, 10:15 UTC, 17 Dec 2026).
- West region status after 10:12 UTC, 17 Dec 2026: unobserved.
- Any region or service beyond east/west and checkout-api/checkout-worker/inventory: unobserved — not mentioned in any observation.
- Relationship between checkout-worker queue depth and checkout-api timeouts: not stated.
- System state after the 10:20 UTC cutoff, 17 Dec 2026: unknown by case definition (case header).
- Verification of any observation: not possible — the case states no live access (case header).
