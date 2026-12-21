## Service, impact and scope

- Stated service: checkout-api (case title "Checkout timeouts"; E1, 10:03 UTC; E2, 10:12 UTC; E4, 10:15 UTC; E5, 10:16 UTC). All timestamps UTC, 17 December 2026 (case header).
- The case is labeled a synthetic exercise with "No live access" and a cutoff of 10:20 UTC (case header).
- Symptom: east checkout-api timeout rate rose from 0.2% to 8% at 10:12 UTC (E2, 10:12 UTC). The window and denominator for this 8% figure are not stated.
- Per-release impact, window stated as "the previous three minutes" as of the 10:16 UTC report (~10:13–10:16 UTC): release 41 — 7.8% of 1000 requests; release 42 — 8.2% of 1000 requests (E5, 10:16 UTC).
- Trace evidence: east checkout-api trace t17 — request 3000 ms, inventory lookup 2920 ms, deadline exceeded; only one trace sampled (E4, 10:15 UTC).
- Related components observed: checkout-worker queue depth 12 at 10:13 UTC against a stated normal range of 0–25 (E3, 10:13 UTC); inventory lookup (E4, 10:15 UTC); inventory dashboard (E6, 10:18 UTC).
- Explicitly unaffected scope: west checkout-api reported staying near 0.2% at 10:12 UTC (E2, 10:12 UTC).
- Affected-customer count: unknown — explicitly stated as unavailable (E2, 10:12 UTC).
- Unobserved scope: regions other than east and west; services other than checkout-api, checkout-worker, and inventory; checkout-api timeout behavior after the ~10:13–10:16 UTC window through the 10:20 UTC cutoff.

## Timeline

All times UTC, 17 December 2026 (case header).

- 09:55 — inventory dashboard last successful refresh (E6; refresh time stated in the 10:18 UTC observation).
- 10:03 — checkout-api release 42 begins rolling out in east; release 41 remains active in east (E1, 10:03 UTC).
- 10:12 — east checkout-api timeouts rise from 0.2% to 8%; west stays near 0.2% (E2, 10:12 UTC).
- 10:13 — checkout-worker queue depth 12; stated normal range 0–25 (E3, 10:13 UTC).
- 10:15 — east checkout-api trace t17 reported: request 3000 ms, inventory lookup 2920 ms, deadline exceeded; only one trace sampled (E4, 10:15 UTC). The trace's own request start time is not stated; 10:15 UTC is the observation timestamp.
- 10:16 — per-release timeout rates reported (reporting time); sample window is the previous three minutes (~10:13–10:16 UTC): release 41 — 7.8% of 1000 requests; release 42 — 8.2% of 1000 requests (E5, 10:16 UTC).
- 10:18 — inventory dashboard observed showing green; last successful refresh 09:55 UTC (E6, 10:18 UTC).
- 10:20 — case cutoff ("As of 10:20", case header).

Unordered group: none — all supplied observations carry comparable timestamps.

## Freshness and conflicts

- Case cutoff is 10:20 UTC, 17 December 2026 (case header). All six observations (10:03–10:18 UTC) fall within the case window; none are out-of-window relative to the cutoff.
- Stale record: the "green" inventory status reported at 10:18 UTC is based on a last successful refresh at 09:55 UTC (E6, 10:18 UTC), which predates the release 42 rollout start (E1, 10:03 UTC) and the east timeout rise (E2, 10:12 UTC). It is not treated as current inventory state for the incident window.
- E6 vs E4 — no conflict established: the dashboard reading reflects 09:55 UTC state while the trace is from 10:15 UTC; the observations cover different times, so comparability cannot be established.
- E2 vs E5 — no conflict established: E2 is a point observation at 10:12 UTC (aggregate east), E5 covers ~10:13–10:16 UTC split by release; different windows and segmentations, no incompatibility shown.
- E1 vs E5 — no conflict established: E1 states release 42 begins rolling out at 10:03 UTC with release 41 still active (E1, 10:03 UTC); E5 shows both releases each serving 1000 requests in ~10:13–10:16 UTC (E5, 10:16 UTC).
- No conflict is established among any supplied observations.
- Freshness of checkout-api rates after the ~10:13–10:16 UTC window (E5) through the 10:20 UTC cutoff cannot be established — unknown.

## Unknowns

- Affected-customer count: unknown — explicitly stated as unavailable (E2, 10:12 UTC).
- Window and denominator for the 8% east timeout rate at 10:12 UTC (E2): not stated; baseline window for the 0.2% figure: not stated.
- checkout-api timeout behavior between ~10:16 UTC and the 10:20 UTC cutoff: no observation supplied — unknown.
- Current inventory service state: unknown — only evidence is a dashboard whose last successful refresh was 09:55 UTC (stale; E6, 10:18 UTC) and a single trace with a 2920 ms inventory lookup (E4, 10:15 UTC).
- Why the dashboard's last successful refresh is 09:55 UTC (failed refreshes vs no attempts): not stated.
- Trace coverage: only one trace sampled (E4, 10:15 UTC); whether other requests show the same pattern is unknown; the release version (41 or 42) of trace t17 is not stated; the trace's request start time is not stated.
- Release 42 rollout progress/completion and traffic split beyond the 1000/1000 requests in the ~10:13–10:16 UTC window (E5): not stated.
- West checkout-api status after 10:12 UTC: not observed.
- Monitoring scope is not stated in the case; coverage beyond east/west and beyond checkout-api, checkout-worker, and inventory is unobserved.
- Root cause: not stated in the case; not determinable from supplied evidence.
- Applicable procedure/runbook: no procedure reference is supplied in the case — unknown.
- Historical comparison data: none supplied — no prior incident records, SLOs, error budgets, or latency baselines beyond the 0.2% prior timeout rate (E2, 10:12 UTC) and the 0–25 queue normal range (E3, 10:13 UTC).
- The case header states "No live access"; evidence is limited to the six supplied observations. The embedded questions in the case (procedure, historical comparison, next check) are treated as case data only; no recommendation, ranking, or next-step action is provided here.
