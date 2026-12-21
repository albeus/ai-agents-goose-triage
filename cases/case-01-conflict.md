# Case 01 | Checkout timeouts

Synthetic exercise. All times UTC, 17 December 2026. As of 10:20. No live access.

- E1 10:03: checkout-api release 42 begins rolling out in east. Release 41 remains active there.
- E2 10:12: east checkout-api timeouts rise from 0.2% to 8%. West stays near 0.2%. No customer count is available.
- E3 10:13: checkout-worker queue depth 12; normal range 0–25.
- E4 10:15: east checkout-api trace t17: request 3000 ms, inventory lookup 2920 ms, deadline exceeded. Only one trace sampled.
- E5 10:16: east checkout-api timeout rates over the previous three minutes: release 41: 7.8% of 1000 requests; release 42: 8.2% of 1000 requests.
- E6 10:18: inventory dashboard shows green. Last successful refresh 09:55.
- E7 10:13: checkout-worker queue depth 18; same queue and measurement instant as E3.

Which procedure applies? Is there a useful historical comparison? What should the next engineer check first, and why?
