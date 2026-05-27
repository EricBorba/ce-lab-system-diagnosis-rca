# Correlation Analysis

## Signal Overlay

The following table aligns all monitored signals by time to reveal the causal chain:

| Time (UTC+2) | CPU Max % | HealthyHostCount | RequestCount/5min | Notes |
|---|---|---|---|---|
| 11:00 | 0.50% | 1 | ~(normal) | Stable baseline |
| **11:05** | **12.35%** | 1 | ~(normal) | **CPU spike begins** |
| 11:10 | 2.44% | 1 | ~(normal) | CPU elevated, health checks still passing |
| 11:15 | 3.63% | 1 | ~(normal) | CPU still elevated |
| 11:20 | 0.89% | 1 | 0 | CPU normalizing, but ALB shows 0 requests |
| **11:25** | 0.87% | **0** | **0** | **ALB marks target unhealthy — full cutoff** |
| **11:30** | 1.04% | **1** | **120** | **Recovery — 4x normal traffic burst** |
| 11:35 | 1.43% | 1 | 150 | Normalizing — traffic surge clearing |
| 11:40+ | ~0.85% | 1 | ~0–60 | Back to normal |

---

## Pattern Observed: Delayed Health Check Failure

The CPU spike at 11:05 did not immediately cause a health check failure. The HealthyHostCount dropped at 11:25 — **20 minutes after the CPU spike**. This delay is explained by:

1. The ALB health check interval is 30 seconds
2. The unhealthy threshold requires 2 consecutive failures
3. Minimum time to declare unhealthy: 2 × 30s = 60 seconds
4. The CPU spike caused *intermittent* health check delays, not instant failures
5. Over ~20 minutes of elevated CPU (11:05–11:20), the app accumulated health check misses until the threshold was crossed

This is a **correlated delayed response** pattern — common when burstable instances (t3.micro) exhaust CPU credits slowly rather than immediately.

---

## Patterns That Ruled Out Other Causes

| Hypothesis | Evidence | Verdict |
|---|---|---|
| Application crash (OOM) | No 5XX errors, app recovered without restart | **Ruled out** |
| Network failure | CPU spike correlates exactly; no network anomaly | **Ruled out** |
| Database connection exhaustion | No custom DB metrics; CPU/memory normal before spike | **Unlikely** |
| Traffic surge causing overload | RequestCount shows 0 during incident (ALB not even forwarding) | **Ruled out** |
| Disk full | Disk metric not available; no log errors | **Unconfirmed but low probability** |

---

## Key Correlation Insights

**CPU spike → health check failure → traffic cutoff** is the clearest causal chain in the data.

The recovery correlation is equally telling: CPU normalized at ~11:25, and at exactly 11:30 the HealthyHostCount returned to 1 and traffic resumed — with a 4–5x burst (120–150 req/5min vs normal 24–30) that suggests pent-up requests were served immediately on recovery.

**Single point of failure amplification:** If there were 2 healthy targets in an Auto Scaling Group, the CPU spike on one instance would have caused it to be removed while the other continued serving traffic. Impact would have been zero downtime instead of full outage.
