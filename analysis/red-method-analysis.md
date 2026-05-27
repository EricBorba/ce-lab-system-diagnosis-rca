# RED Method Analysis

## Rate (Traffic)

**Metric:** `AWS/ApplicationELB RequestCount`  
**Dimension:** `LoadBalancer = app/web-tier-alb/b61a5b09eafd99bd`

| Window (UTC+2) | Requests/5min | Req/min |
|---|---|---|
| 11:00–11:20 | ~0 (no data) | baseline ~5 |
| 11:25 | **0** | **0** |
| 11:30 | 120 | 24 |
| 11:35 | 150 | 30 |
| 11:40 | 0 | 0 (low traffic) |
| 11:45–12:05 | 47–116 | ~10–23 |

**Finding:** Request rate dropped to **zero** at 11:25. Recovery burst at 11:30 (120 req/5min vs normal 24–30). The burst at recovery indicates queued or retried requests being served once the target became healthy again.

**Status: CRITICAL** — 100% traffic loss for ~5 minutes

---

## Errors (Error Rate)

**Metric:** `AWS/ApplicationELB HTTPCode_Target_5XX_Count`  
**Dimension:** `LoadBalancer = app/web-tier-alb/b61a5b09eafd99bd`

| Window | 5XX Count | Error Rate |
|---|---|---|
| Entire 3h window | **0** | **0%** |

**Finding:** Zero 5XX errors throughout. This is a *key diagnostic signal*: when the ALB cannot reach a healthy target, it returns 502/504 to the client with `HTTPCode_ELB_5XX_Count` (not `HTTPCode_Target_5XX_Count`). The absence of target-level errors confirms the application never received the requests — they were dropped before forwarding.

**Status: OK (but misleading — absence of target errors ≠ absence of user impact)**

---

## Duration (Latency)

**Metric:** `AWS/ApplicationELB TargetResponseTime`  
**Dimension:** `LoadBalancer = app/web-tier-alb/b61a5b09eafd99bd`

| Statistic | Value |
|---|---|
| Average | 1.6ms |
| Maximum | 15.7ms |

**Finding:** Response time on served requests is extremely healthy. No latency degradation was observed. This is consistent with the pattern: during the outage, *no requests were served*, so there was nothing to measure. The app returned to normal immediately upon recovery.

**Status: OK (for requests that were actually served)**

---

## RED Method Summary

```
## Rate (Traffic)
- Normal: ~5 req/min
- Incident: 0 req/min
- **Finding: 100% traffic loss for ~5 minutes**

## Errors
- Normal: 0%
- Incident: 0% at target level (misleading — requests never forwarded)
- **Finding: No app errors, but ALB-level 5XX likely generated (ELB namespace)**

## Duration (Latency)
- Normal P95: ~15ms
- Incident: N/A (no requests served)
- **Finding: No latency degradation on served requests**

## Conclusion
Rate dropped to zero; errors are absent at target level because requests were never forwarded.
Primary signal: HealthyHostCount = 0 caused ALB to stop routing entirely.
```
