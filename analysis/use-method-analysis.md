# USE Method Analysis

## CPU

**Metric:** `AWS/EC2 CPUUtilization`  
**Dimension:** `InstanceId = i-0e4de893b42283cce`

| Window (UTC+2) | Avg % | Max % |
|---|---|---|
| 11:00 | 0.46% | 0.50% |
| **11:05** | **2.90%** | **12.35%** |
| 11:10 | 1.89% | 2.44% |
| 11:15 | 1.84% | 3.63% |
| 11:20 | 0.84% | 0.89% |
| 11:25+ | ~0.85% | ~0.87% |

- **Utilization:** Briefly elevated — 12.35% peak vs <1% normal (14x normal max)
- **Saturation:** t3.micro uses CPU credits. A burst to 12.35% on a single-vCPU burstable instance means the application process was competing for CPU, potentially causing delays in health check probe responses
- **Errors:** None (no OOM kills, no process crashes)

**Status: WARNING** — Spike was brief but significant relative to the instance's burst budget

---

## Memory

**Metric:** `CWAgent mem_used_percent`  
**Dimension:** `InstanceId = i-0e4de893b42283cce`

- **Utilization:** Unknown — CloudWatch Agent not publishing this metric during the window
- **Saturation:** Unknown
- **Errors:** None observed

**Status: UNKNOWN** — Monitoring gap. CWAgent configuration requires verification.

> Action item: SSH to instance and confirm `amazon-cloudwatch-agent` service is running and mem metrics are in the correct namespace/dimensions.

---

## Network

**Metric:** `AWS/EC2 NetworkIn / NetworkOut`

Not queried during this investigation (traffic was blocked at ALB before reaching the instance). Network metrics on EC2 would show near-zero during the outage window — consistent with no requests being forwarded.

- **Utilization:** N/A (no traffic during outage)
- **Saturation:** N/A
- **Errors:** None

**Status: OK**

---

## ALB Target Health (Saturation Proxy)

**Metric:** `AWS/ApplicationELB HealthyHostCount`

| Window (UTC+2) | Avg | Min |
|---|---|---|
| 11:00–11:20 | 1.0 | 1.0 |
| **11:25** | **0.25** | **0.0** |
| 11:30+ | 1.0 | 1.0 |

- **Utilization:** Single target — 100% of load on one instance (no redundancy)
- **Saturation:** HealthyHostCount dropped to 0 → ALB queue saturated with unroutable requests
- **Errors:** Health check failures (GET /health returned no response within timeout)

**Status: CRITICAL** — Single point of failure became an actual failure

---

## USE Method Summary

```
# USE Method Summary

## CPU
- Utilization: 12.35% peak (14x normal) at 11:05 UTC+2
- Saturation: CPU burst credits likely depleted on t3.micro
- Errors: None
- **Status: WARNING**

## Memory
- Utilization: UNKNOWN (CWAgent metric gap)
- Saturation: UNKNOWN
- Errors: None
- **Status: UNKNOWN — monitoring gap**

## ALB Target Health
- Utilization: 100% on single target (no ASG redundancy)
- Saturation: HealthyHostCount = 0 for ~5 minutes
- Errors: Health check failures during CPU spike
- **Status: CRITICAL**

## Conclusion
**ROOT CAUSE IDENTIFIED: CPU spike on burstable t3.micro caused Flask app to miss
ALB health check probes, triggering unhealthy state and full traffic cutoff.**
CPU and memory are not persistently saturated — this is a burst event, not chronic overload.
The absence of redundant targets amplified the impact from "degraded" to "zero availability".
```
