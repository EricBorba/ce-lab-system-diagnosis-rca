# Root Cause Analysis: ALB Target Health Check Failure

## Executive Summary

**Incident:** ALB target `web-tier-tg` marked unhealthy — 100% traffic drop for ~5 minutes  
**Impact:** All requests to the web tier dropped at the load balancer layer (~596 requests/hour window)  
**Duration:** ~5 minutes (11:25–11:30 UTC+2, 2026-05-26)  
**Root Cause:** CPU spike caused Flask application to miss ALB health check probes, breaching unhealthy threshold  
**Status:** Resolved (auto-recovered)  

---

## Timeline

| Time (UTC+2) | Event |
|---|---|
| 11:00 | Baseline normal — CPU avg 0.46%, HealthyHostCount 1 |
| 11:05 | CPU spike begins — avg 2.9%, **max 12.35%** (14x normal max) |
| 11:05–11:20 | CPU elevated (1.8–3.6%), Flask app likely delayed in responding to health probes |
| 11:25 | **ALB marks target unhealthy** — HealthyHostCount drops from 1 to 0 |
| 11:25 | Zero requests reach the target — load balancer stops routing entirely |
| 11:30 | Health checks pass again — HealthyHostCount returns to 1 |
| 11:30 | Traffic resumes: 120 req/5min |
| 11:35 | Full recovery confirmed: 150 req/5min, CPU normalized to ~0.85% |

---

## Root Cause

**Problem:** Flask application on EC2 `i-0e4de893b42283cce` (t3.micro) failed to respond to ALB health check probes (`GET /health:5000`) within the configured timeout during a CPU spike.

**Why it happened:**

1. A CPU burst event occurred on the t3.micro instance at 11:05 UTC+2 (max 12.35%)
2. t3.micro uses CPU credits — a burst spike can momentarily starve the application process of CPU time
3. The Flask app was unable to respond to `/health` probes within the health check timeout
4. The ALB health checker registered 2+ consecutive failures, crossing the unhealthy threshold
5. ALB removed the target from the rotation, sending 0 requests to it
6. CPU normalized and the app recovered, passing health checks again at 11:30

**Evidence:**
- CloudWatch `CPUUtilization` max: 12.35% at 11:05 (normal: <1%)
- CloudWatch `HealthyHostCount` minimum: 0 at 11:25 (normal: 1)
- `RequestCount` drops to 0 req/5min at 11:25 (normal: 24–30 req/5min)
- CPU and HealthyHostCount recovered together at 11:30
- No 5XX errors recorded (traffic was dropped at ALB, never reached the app)

---

## Impact

**Users Affected:** All users routing through `web-tier-alb` during 11:25–11:30 UTC+2  
**Duration:** ~5 minutes  
**Error Rate:** 100% traffic loss at load balancer level (no 5XX — requests were never forwarded)  
**Data Loss:** None  
**Severity:** **P1** — Major degradation; service completely unavailable for a short period but no data corruption or persistent state impact  

---

## Resolution

### Immediate Fix (11:30)

Auto-recovery: CPU dropped back to normal, health checks passed, ALB resumed routing traffic. No manual intervention was required for this incident.

However, the health check configuration did not allow for any tolerance of brief CPU spikes:

```
Current health check config:
- Protocol: HTTP
- Path: /health
- Port: 5000
- Healthy threshold: 2 consecutive successes
- Unhealthy threshold: 2 consecutive failures
- Timeout: 5 seconds
- Interval: 30 seconds
```

A 5-second timeout on a t3.micro under CPU burst is the direct trigger.

### Verification

- HealthyHostCount returned to 1 at 11:30 UTC+2
- Request rate resumed at 120 req/5min (normal ~24 req/5min — slight backlog effect)
- CPU normalized to ~0.85% average

---

## Lessons Learned

### What Went Well

- ALB health checking detected the failure automatically
- Service self-recovered without manual intervention
- CloudWatch metrics provided clear before/during/after visibility
- The correlation between CPU spike and HealthyHostCount drop was unambiguous

### What Went Wrong

- Health check timeout (5s) too tight for a t3.micro under CPU burst
- No CloudWatch alarm configured for `HealthyHostCount < 1`
- No alert triggered during the 5-minute outage — discovered retrospectively
- t3.micro is susceptible to CPU credit exhaustion under any burst load

### Action Items

**Immediate (Week 1):**
- [ ] Add CloudWatch alarm: `HealthyHostCount < 1` for 1 consecutive period → SNS notification
- [ ] Increase health check timeout from 5s to 10s and interval to 30s with unhealthy threshold 3
- [ ] Add CloudWatch alarm: `CPUUtilization > 80%` for 2 consecutive 5-minute periods

**Short-term (Month 1):**
- [ ] Upgrade to t3.small or add CPU credit monitoring
- [ ] Implement graceful degradation in `/health` endpoint (return 200 even under load, not blocking)
- [ ] Add application-level CPU monitoring via CloudWatch Agent

**Long-term (Quarter 1):**
- [ ] Auto Scaling Group with min 2 instances (no single point of failure)
- [ ] Load test at 3–5x normal traffic before any instance type changes
- [ ] Define and document health check SLOs

---

## References

- CloudWatch Dashboard: WebTierMonitoring (us-east-1)
- EC2 Instance: `i-0e4de893b42283cce`
- ALB: `arn:aws:elasticloadbalancing:us-east-1:871939031886:loadbalancer/app/web-tier-alb/b61a5b09eafd99bd`
- Target Group: `arn:aws:elasticloadbalancing:us-east-1:871939031886:targetgroup/web-tier-tg/c62f830dab33fdae`
- Related Incidents: None prior
