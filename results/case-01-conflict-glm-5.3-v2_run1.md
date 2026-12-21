## Service, impact and scope

- Stated service: checkout-api (case title "Checkout timeouts"; E1 10:03 UTC, E2 10:12 UTC, E4 10:15 UTC, E5 10:16 UTC, all 17 Dec 2026).
- Related components named in observations: checkout-worker queue (E3, E7 — 10:13 UTC), inventory lookup within east checkout-api trace t17 (E4 — 10:15 UTC), inventory dashboard (E6 — 10:18 UTC).
- Observed symptom, east: checkout-api timeouts rose from 0.2% to 8% (E2 — 10:12 UTC).
- Per-release rates, east, window ≈10:13–10:16 UTC: release 41 — 7.8% of 1000 requests (78 requests); release 42 — 8.2% of 1000 requests (82 requests) (E5 — observed 10:16 UTC).
- Single-trace detail, east: trace t17 — request 3000 ms, inventory lookup 2920 ms, deadline exceeded; only one trace sampled (E4 — 10:15 UTC).
- Queue observation: checkout-worker queue depth reported as 12 (E3 — 10:13 UTC) and as 18 (E7 — 10:13 UTC) at the same queue and measurement instant; stated normal range 0–25 (E3 — 10:13 UTC); both reported values fall within that stated range.
- Affected boundary: east (E2, E4, E5).
- Explicitly unaffected scope: west checkout-api timeouts "near 0.2%" (E2 — 10:12 UTC).
- Impact denominators and windows as stated: 1000 requests per release over the three minutes preceding 10:16 UTC (E5); no customer count available (E2 — 10:12 UTC).
- Unobserved scope (not stated; not extrapolated): west per-release rates; west request volumes; customer counts; inventory service state after 09:55 UTC; system behavior between 10:18 UTC and the 10:20 UTC cutoff; any region or service other than those named.

## Timeline

All times UTC, 17 December 2026; case cutoff 10:20 UTC.

- 09:55 — inventory dashboard last successful refresh (data time reported in E6; observed at 10:18 UTC).
- 10:03 — E1: checkout-api release 42 begins rolling out in east; release 41 remains active there.
- 10:12 — E2: east checkout-api timeouts rise from 0.2% to 8%; west near 0.2%; no customer count available.
- 10:13 — E3: checkout-worker queue depth 12; stated normal range 0–25.
- 10:13 — E7: checkout-worker queue depth 18; same queue and measurement instant as E3.
- 10:15 — E4: east checkout-api trace t17 — request 3000 ms, inventory lookup 2920 ms, deadline exceeded; only one trace sampled. (Case does not distinguish whether 10:15 is capture time or reporting time.)
- 10:16 — E5 (observation time; measurement window ≈10:13–10:16 UTC): east timeout rates — release 41: 7.8% of 1000 requests; release 42: 8.2% of 1000 requests.
- 10:18 — E6 (observation time): inventory dashboard shows green; underlying data from the 09:55 UTC refresh.
- 10:20 — case cutoff ("As of 10:20"); no observations exist after 10:18 UTC.

Unordered group: none — all seven observations carry stated event times.

## Freshness and conflicts

- Stated freshness rules: all times UTC, 17 Dec 2026; case current "as of 10:20"; synthetic exercise; no live access (case header).
- All observations E1–E7 (10:03–10:18 UTC) precede the 10:20 UTC cutoff; none are out-of-window as records.
- Stale data: E6 (observed 10:18 UTC) reports the inventory dashboard green, but its last successful refresh was 09:55 UTC (E6) — 17 minutes before the stated symptom onset (E2 — 10:12 UTC), 23 minutes old at observation, 25 minutes old at cutoff. This reading does not cover the incident window and is not treated as current.
- Conflict, queue depth: E3 (10:13 UTC) reports 12; E7 (10:13 UTC) reports 18 for the same queue at the same measurement instant. Both preserved side by side; no winner chosen. Both values lie within the stated normal range 0–25 (E3 — 10:13 UTC).
- Side by side, not directly comparable: E2 (10:12 UTC) reports an east-wide timeout rate of 8%; E5 (window ≈10:13–10:16 UTC) reports per-release rates of 7.8% (release 41) and 8.2% (release 42). Different times, windows, and granularity; no winner chosen.
- Reported as stated, without inference: E5 (10:16 UTC) shows both release 41 (7.8%) and release 42 (8.2%) with elevated east timeout rates, while E1 (10:03 UTC) states release 42 began rolling out in east with release 41 remaining active.

## Unknowns

- Affected customer count: unknown — E2 (10:12 UTC) explicitly states no customer count is available.
- True checkout-worker queue depth at 10:13 UTC: unknown — E3 reports 12 and E7 reports 18 at the same instant for the same queue.
- Inventory service health during the incident window (after 09:55 UTC): unknown — the only status reading (E6, green) is based on the 09:55 UTC refresh.
- Representativeness of trace t17: unknown — only one trace was sampled (E4 — 10:15 UTC).
- Whether the release 42 rollout completed, and the release traffic split outside the ≈10:13–10:16 UTC window: unknown.
- West per-release timeout rates and west request volumes: unobserved — only an aggregate west rate near 0.2% is stated (E2 — 10:12 UTC).
- Measurement window behind E2's rise from 0.2% to 8%: not stated — whether 10:12 UTC is a point reading or a window endpoint is unknown.
- Whether E4's 10:15 UTC is trace capture time or reporting time: not stated.
- System state between the last observation (10:18 UTC) and the 10:20 UTC cutoff: unobserved — whether the elevated east rate persisted to cutoff is unknown.
- Root cause: unknown — not inferable from the supplied observations.
- Which procedure applies: unknown — no procedure or runbook is referenced anywhere in the case.
- Useful historical comparison: unknown — the case supplies no historical data; the only comparison present is E5's concurrent release-41 vs release-42 comparison within the ≈10:13–10:16 UTC incident window.
- What the next engineer should check first: not stated in the case, and recommending next actions is outside this extraction — unknown.
- Limits on evidence: the case states "no live access," so no data beyond E1–E7 is obtainable from this case.
