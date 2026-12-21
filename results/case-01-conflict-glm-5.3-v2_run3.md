## Service, impact and scope

- Service under observation: checkout-api (E1, 10:03 UTC; E2, 10:12 UTC; E4, 10:15 UTC; E5, 10:16 UTC).
- Supporting components observed: checkout-worker queue (E3, 10:13 UTC; E7, 10:13 UTC); inventory dashboard (E6, 10:18 UTC); inventory lookup within a checkout-api trace (E4, 10:15 UTC).
- Symptom: east checkout-api timeouts rose from 0.2% to 8% (E2, 10:12 UTC).
- Symptom detail, trace t17 (east checkout-api): request 3000 ms; inventory lookup 2920 ms; deadline exceeded (E4, 10:15 UTC).
- Symptom detail, per release, window = previous three minutes (≈10:13–10:16 UTC): release 41 timeout rate 7.8% of 1000 requests; release 42 timeout rate 8.2% of 1000 requests (E5, 10:16 UTC).
- Explicitly unaffected scope: west checkout-api timeouts stayed near 0.2% (E2, 10:12 UTC).
- Affected boundary: east region only is reported affected; west is reported unaffected (E2, 10:12 UTC).
- Measured impact limits: no customer count is available (E2, 10:12 UTC).
- Denominator for the 8% east rate at 10:12 UTC: not stated (E2, 10:12 UTC); denominators of 1000 requests per release are stated only for the E5 window (E5, 10:16 UTC).
- Queue depth readings at 10:13 UTC: 12 (E3, 10:13 UTC) and 18 (E7, 10:13 UTC); stated normal range 0–25 (E3, 10:13 UTC).
- Unobserved scope: customer count (E2, 10:12 UTC); any region beyond east and west; checkout-worker behavior beyond the two depth readings; inventory service health during the incident window; cause of the timeout rise.

## Timeline

All times UTC, 17 December 2026 (case header).

1. 10:03 UTC (E1): checkout-api release 42 begins rolling out in east; release 41 remains active there.
2. 10:12 UTC (E2): east checkout-api timeouts rise from 0.2% to 8%; west stays near 0.2%; no customer count available.
3. 10:13 UTC (E3): checkout-worker queue depth 12; normal range 0–25.
4. 10:13 UTC (E7): checkout-worker queue depth 18; same queue and measurement instant as E3.
5. 10:15 UTC (E4): east checkout-api trace t17: request 3000 ms; inventory lookup 2920 ms; deadline exceeded; only one trace sampled.
6. 10:16 UTC (E5): east checkout-api timeout rates over the previous three minutes (measurement window ≈10:13–10:16 UTC, distinct from the 10:16 UTC report time): release 41 7.8% of 1000 requests; release 42 8.2% of 1000 requests.
7. 10:18 UTC (E6): inventory dashboard shows green; last successful refresh 09:55 UTC (observation time 10:18 UTC; data timestamp 09:55 UTC).

No events with unknown or incomparable times; no unordered group required.

## Freshness and conflicts

- Case cutoff: as of 10:20 UTC, 17 December 2026 (case header); all observations E1–E7 fall within this window.
- Stale record: E6 (observed 10:18 UTC) reflects inventory data last refreshed 09:55 UTC (E6), which precedes the timeout rise observed at 10:12 UTC (E2); the "green" reading is out-of-window for the incident and is not treated as current inventory health.
- Conflict, same queue and measurement instant, 10:13 UTC: E3 reports queue depth 12 (E3, 10:13 UTC); E7 reports queue depth 18 (E7, 10:13 UTC). Both preserved; no winner chosen.
- Distinct, non-compared measurements: E2 (10:12 UTC, aggregate point-in-time rise to 8%) and E5 (10:16 UTC, per-release rates over ≈10:13–10:16 UTC) use different windows and granularity; no conflict resolution attempted.
- Distinct, non-compared scopes: E4 (10:15 UTC, one sampled trace showing inventory lookup 2920 ms) and E6 (10:18 UTC, dashboard green, data as of 09:55 UTC) describe different scopes and freshness; preserved side by side; no winner chosen.
- Consistency noted without inference: E1 (10:03 UTC) states both releases active in east; E5 (10:16 UTC) shows both releases each served 1000 requests in the prior three minutes.
- Freshness limit: case header states "No live access"; no observation can be re-checked or updated beyond the supplied records.

## Unknowns

- Which procedure applies: unknown; no procedure or runbook is referenced anywhere in the case.
- Useful historical comparison: unknown beyond two stated baselines — timeout baseline 0.2% (E2, 10:12 UTC) and queue-depth normal range 0–25 (E3, 10:13 UTC); no prior-release, prior-incident, or SLO history is supplied.
- What the next engineer should check first: unknown; not stated in the case, and recommending actions is outside this record's scope.
- Cause of the east timeout rise: unknown; not inferable from the supplied records.
- Number of affected customers: unknown; explicitly unavailable (E2, 10:12 UTC).
- Request denominator for the 8% east rate at 10:12 UTC: unknown (E2).
- True queue depth at 10:13 UTC: unknown due to conflicting readings E3 (12) and E7 (18).
- Inventory service health after 09:55 UTC: unknown; dashboard last successful refresh 09:55 UTC (E6, 10:18 UTC).
- Representativeness of trace t17: unknown; only one trace sampled (E4, 10:15 UTC).
- Release 42 rollout completion status and traffic split outside the E5 window: unknown.
- West region detail beyond timeout rate near 0.2%: unobserved (E2, 10:12 UTC).
