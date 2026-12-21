## Service, impact and scope

Time reference: all timestamps below are UTC on 17 December 2026; case cutoff 10:20 UTC; case states "synthetic exercise" and "no live access" (case header).

- Service: checkout-api (E1, 10:03 UTC; E2, 10:12 UTC; E4, 10:15 UTC; E5, 10:16 UTC).
- Service: checkout-worker, observed via queue depth (E3, 10:13 UTC; E7, 10:13 UTC).
- Service: inventory lookup within checkout-api requests (E4, 10:15 UTC) and an inventory dashboard (E6, 10:18 UTC).
- Symptom: east checkout-api timeouts rose from 0.2% to 8% (E2, 10:12 UTC); denominator for this 8% rate is not stated.
- Symptom: west checkout-api timeout rate "near 0.2%" (E2, 10:12 UTC).
- Symptom: east checkout-api trace t17 — request 3000 ms, inventory lookup 2920 ms, deadline exceeded (E4, 10:15 UTC).
- Sample size: only one trace sampled (E4, 10:15 UTC).
- Measured rates over the three minutes prior to the 10:16 UTC report: release 41 — 7.8% of 1000 requests; release 42 — 8.2% of 1000 requests (E5, 10:16 UTC).
- Queue depth readings: 12 (E3, 10:13 UTC) and 18 (E7, 10:13 UTC); stated normal range 0–25 (E3, 10:13 UTC); both readings fall within that stated range.
- Inventory dashboard shows green; last successful refresh 09:55 UTC (E6, 10:18 UTC).
- Affected boundary (as stated): east region, checkout-api (E2, 10:12 UTC; E4, 10:15 UTC; E5, 10:16 UTC).
- Explicitly unaffected scope (as stated): west checkout-api, near 0.2% timeouts (E2, 10:12 UTC).
- Unobserved scope: affected customer count — explicitly unavailable (E2, 10:12 UTC).
- Unobserved scope: regions other than east and west — no observations in the case.
- Unobserved scope: services other than checkout-api, the checkout-worker queue, and inventory lookup/dashboard — no observations in the case.
- Unobserved scope: customer-facing impact (orders, revenue, SLAs) — no observations in the case.

## Timeline

Ordered by event time; all times UTC, 17 December 2026.

1. 10:03 — E1: checkout-api release 42 begins rolling out in east; release 41 remains active there.
2. 10:12 — E2: east checkout-api timeouts rise from 0.2% to 8%; west stays near 0.2%; no customer count available.
3. 10:13 — E3: checkout-worker queue depth 12; normal range 0–25.
4. 10:13 — E7: checkout-worker queue depth 18; same queue and same measurement instant as E3. (Listed last in the case; event time equals E3's.)
5. 10:15 — E4: east checkout-api trace t17 — request 3000 ms; inventory lookup 2920 ms; deadline exceeded; only one trace sampled.
6. 10:16 — E5: report of east checkout-api timeout rates over the previous three minutes (window = the three minutes before the 10:16 UTC report; exact bounds not stated): release 41 7.8% of 1000 requests; release 42 8.2% of 1000 requests. Sample window and report time are distinct.
7. 10:18 — E6: inventory dashboard shows green; underlying data from last successful refresh 09:55 UTC. Report time (10:18 UTC) and data time (09:55 UTC) are distinct.

- Case cutoff: 10:20 UTC (case header); latest observation is 10:18 UTC (E6).
- No observations have unknown or incomparable event times; no unordered group is required.

## Freshness and conflicts

Freshness basis: case cutoff 10:20 UTC, 17 December 2026 (case header). All seven observations fall within the case window (10:03–10:18 UTC).

Stale or not-current records:
- E6 (reported 10:18 UTC): the "green" status rests on data last refreshed 09:55 UTC; it does not cover the period after 09:55 UTC, which includes the timeout rise reported at 10:12 UTC (E2). It must not be treated as current for the incident period.
- E5 (reported 10:16 UTC): rates cover only the three minutes before the 10:16 UTC report; a bounded historical window, not a point-in-time reading at 10:16 UTC. Within the case window.
- E4 (10:15 UTC): single sampled trace; sample size 1; representativeness unknown.
- E2 (10:12 UTC): point-in-time rise report with unstated denominator; a different measurement window from E5.

Conflicts (preserved side by side; no winner chosen):
- Queue depth at the same queue and same measurement instant, 10:13 UTC: E3 reports 12; E7 reports 18. The case supplies no basis to reconcile these values.
- Inventory observations: E4 (10:15 UTC) shows one trace with inventory lookup 2920 ms and deadline exceeded; E6 (10:18 UTC) shows the inventory dashboard green on data refreshed 09:55 UTC. Different scopes (single sampled trace vs. dashboard aggregate) and different data times (10:15 UTC vs. no fresher than 09:55 UTC); both retained. Whether they conflict on current inventory state cannot be established — the dashboard's freshness after 09:55 UTC is unknown.
- Not treated as conflicts: E2's 8% (10:12 UTC) and E5's 7.8%/8.2% (window ending at the 10:16 UTC report) measure different windows; both retained as stated.

## Unknowns

- Affected customer count: unknown — explicitly unavailable (E2, 10:12 UTC).
- Denominator for the 8% east timeout rate at 10:12 UTC: unknown — not stated (E2).
- Root cause: unknown — the case contains no causal finding; none is inferred here.
- Which release, if either, is implicated: unknown — release 41 (7.8% of 1000) and release 42 (8.2% of 1000) both show elevated rates over the same window (E5, 10:16 UTC); the case does not distinguish them.
- Inventory service state between 09:55 and 10:18 UTC: unknown — only one sampled trace (E4, 10:15 UTC) and a dashboard whose last refresh was 09:55 UTC (E6, 10:18 UTC) exist.
- What the inventory dashboard's "green" measures: unknown — no metric definition supplied.
- True queue depth at 10:13 UTC: unknown — conflicting readings 12 (E3) and 18 (E7) at the same instant; no reconciling evidence in the case.
- Checkout-worker state beyond queue depth: unknown — no other worker metrics supplied (E3, E7).
- Scope beyond east/west checkout-api, the checkout-worker queue, and inventory: unobserved — no data in the case.
- Customer-facing impact (orders, revenue, SLAs): unknown — not observed.
- Events after the 10:20 UTC cutoff: unknown — case states "As of 10:20. No live access" (case header).
- Applicable procedure: unknown — no procedure is identified anywhere in the supplied case.
- Historical comparison: none supplied beyond in-case reference levels — prior timeout level 0.2% (E2, 10:12 UTC) and stated normal queue range 0–25 (E3, 10:13 UTC); no past-incident data is present.
- Next check for the oncoming engineer: not determinable from the case — the case supplies no next-step evidence, and no recommendation is made in this record.
