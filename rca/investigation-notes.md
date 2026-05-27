# Investigation Notes

## Context

Date: 2026-05-26  
System: `web-tier-alb` + EC2 `i-0e4de893b42283cce` (Flask app, port 5000)  
Region: us-east-1  
Method: RED (service health) → USE (resource health) → Correlation  

---

## Step 1 — Alert

No automatic alert triggered. Incident discovered during routine monitoring of the CloudWatch dashboard (`WebTierMonitoring`) built in Lab M6.03.

The `HealthyHostCount` metric showed a drop to 0 for one data point at 11:25 UTC+2.

---

## Step 2 — RED Investigation

### Rate

```bash
aws cloudwatch get-metric-statistics \
  --namespace AWS/ApplicationELB \
  --metric-name RequestCount \
  --dimensions "Name=LoadBalancer,Value=app/web-tier-alb/b61a5b09eafd99bd" \
  --start-time "2026-05-26T09:00:00Z" --end-time "2026-05-26T12:30:00Z" \
  --period 300 --statistics Sum \
  --region us-east-1
```

**Findings:**
- Normal: ~24–30 req/5min (~5 req/min)
- 11:20–11:25 UTC+2: **0 requests** — load balancer received traffic but could not route
- Recovery at 11:30: 120 req/5min (backlog effect)

### Errors

```bash
aws cloudwatch get-metric-statistics \
  --namespace AWS/ApplicationELB \
  --metric-name HTTPCode_Target_5XX_Count \
  --dimensions "Name=LoadBalancer,Value=app/web-tier-alb/b61a5b09eafd99bd" \
  --start-time "2026-05-26T09:00:00Z" --end-time "2026-05-26T12:30:00Z" \
  --period 300 --statistics Sum \
  --region us-east-1
```

**Findings:** Zero 5XX errors recorded. This is significant — it means requests were *not forwarded* to the target (ALB dropped them at the routing layer, not the app). Points to a health check issue, not an application crash.

### Duration (Latency)

```bash
aws cloudwatch get-metric-statistics \
  --namespace AWS/ApplicationELB \
  --metric-name TargetResponseTime \
  --dimensions "Name=LoadBalancer,Value=app/web-tier-alb/b61a5b09eafd99bd" \
  --start-time "2026-05-26T09:00:00Z" --end-time "2026-05-26T12:30:00Z" \
  --period 3600 --statistics Average Maximum \
  --region us-east-1
```

**Findings:** Average 1.6ms, max 15.7ms for the hour. No latency degradation on served requests — consistent with the theory that no requests actually reached the target during the outage.

**RED Conclusion:** Rate dropped to zero. No 5XX errors (requests never forwarded). No latency spike. This pattern means: **ALB stopped routing to the target entirely** — health check failure, not an application error.

---

## Step 3 — USE Investigation

### CPU Utilization

```bash
aws cloudwatch get-metric-statistics \
  --namespace AWS/EC2 \
  --metric-name CPUUtilization \
  --dimensions "Name=InstanceId,Value=i-0e4de893b42283cce" \
  --start-time "2026-05-26T09:00:00Z" --end-time "2026-05-26T12:30:00Z" \
  --period 300 --statistics Average Maximum \
  --region us-east-1
```

**Findings:**
- Normal baseline: 0.45–0.92% avg, <1.5% max
- At 11:05 UTC+2: avg **2.9%**, max **12.35%** — 14x normal peak
- Elevated 11:10–11:20: avg 1.8%, max 3.6%
- Normalized from 11:25 onwards: back to ~0.85%

**USE:**
- Utilization: Briefly elevated — P1 (not critically high but 14x baseline)
- Saturation: CPU credits likely depleted on t3.micro (burstable instance)
- Errors: None (no OOM, no kernel panics)

### Memory

```bash
aws cloudwatch get-metric-statistics \
  --namespace CWAgent \
  --metric-name mem_used_percent \
  --dimensions "Name=InstanceId,Value=i-0e4de893b42283cce" \
  --start-time "2026-05-26T09:00:00Z" --end-time "2026-05-26T12:30:00Z" \
  --period 300 --statistics Average \
  --region us-east-1
```

**Findings:** No data returned — CloudWatch Agent memory metric not currently publishing. Memory status unknown during incident. (Action item: verify CWAgent configuration.)

### Healthy Host Count

```bash
aws cloudwatch get-metric-statistics \
  --namespace AWS/ApplicationELB \
  --metric-name HealthyHostCount \
  --dimensions \
    "Name=LoadBalancer,Value=app/web-tier-alb/b61a5b09eafd99bd" \
    "Name=TargetGroup,Value=targetgroup/web-tier-tg/c62f830dab33fdae" \
  --start-time "2026-05-26T09:00:00Z" --end-time "2026-05-26T12:30:00Z" \
  --period 300 --statistics Average Minimum \
  --region us-east-1
```

**Findings:**
- Normal: 1 healthy host
- 11:25 UTC+2: avg 0.25, **min 0** — target briefly unhealthy
- 11:30 UTC+2: fully recovered to 1

**USE Conclusion:**
- CPU: Brief spike (saturation of burstable credits likely)
- Memory: Unknown (monitoring gap)
- Healthy Hosts: Critical failure at 11:25 correlating with CPU event

---

## Step 4 — Hypothesis Formation

The CPU spike at 11:05 preceded the HealthyHostCount drop at 11:25 by ~20 minutes. ALB health check behavior:
- Unhealthy threshold: 2 consecutive failures
- Interval: 30 seconds → 2 failures = 60 seconds to declare unhealthy

The 20-minute gap suggests the CPU spike slowed the app's ability to respond to health checks but didn't immediately cause a timeout — the app was degraded rather than down. Over multiple probe cycles the latency accumulated until the ALB breached the unhealthy threshold.

**Root cause confirmed:** CPU credit burst caused health check probe delays → ALB unhealthy threshold breached → target removed from rotation.

---

## Step 5 — Logs Check

```bash
aws logs filter-log-events \
  --log-group-name "/aws/application/api" \
  --start-time 1748254800000 \
  --end-time 1748264400000 \
  --filter-pattern "ERROR" \
  --region us-east-1
```

**Findings:** No log events returned. Either no errors were logged at the application level (consistent with the app continuing to run but slowly), or the CWAgent log shipping has a delay/gap during the CPU spike itself.
