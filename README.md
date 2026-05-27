# System Diagnosis RCA — Health Check Failure Incident

Root Cause Analysis for a real availability incident on the `web-tier-alb` production web tier (Ironhack Cloud Engineering Bootcamp — Lab M6.04).

---

## Investigation Summary

On **2026-05-26**, the ALB target `web-tier-tg` (EC2 `i-0e4de893b42283cce`) was marked **unhealthy** by the Application Load Balancer for approximately **5 minutes** (11:25–11:30 UTC+2). During this window, `HealthyHostCount` dropped to 0 and all requests were dropped at the load balancer level — no traffic reached the application.

Investigation using the **RED** (Rate, Errors, Duration) and **USE** (Utilization, Saturation, Errors) frameworks identified a brief CPU spike at 11:05 UTC+2 (max 12.35%) as the initiating event that caused the Flask application to miss ALB health check probes, triggering the unhealthy state.

---

## Key Findings

| Signal | Normal Baseline | During Incident | Change |
|---|---|---|---|
| Request Rate | ~24 req/5min | **0 req/5min** | -100% |
| Error Rate | 0% | N/A (no traffic reached target) | — |
| Healthy Hosts | 1 | **0** | -100% |
| CPU (avg/5min) | ~0.85% | **2.9% avg / 12.35% max** | +14x peak |
| Response Time | 1.6ms avg | N/A | — |

**Root Cause:** CPU spike caused the Flask app to miss consecutive ALB health check probes (`GET /health` on port 5000), breaching the unhealthy threshold and triggering a full traffic cutoff.

---

## Timeline of Discovery

| Time (UTC+2) | Event |
|---|---|
| 11:00 | Baseline: CPU ~0.46%, HealthyHostCount 1, normal traffic |
| 11:05 | **CPU spike detected** — avg 2.9%, max 12.35% |
| 11:10–11:20 | CPU elevated (1.8–2.9%), health checks likely timing out |
| 11:25 | **ALB marks target unhealthy** — HealthyHostCount drops to 0 |
| 11:25 | Request traffic to target: **0 req/5min** (load balancer stops routing) |
| 11:30 | **Service recovers** — HealthyHostCount returns to 1 |
| 11:30 | Traffic resumes: 120 req/5min |
| 11:35 | Normal operation confirmed: 150 req/5min, CPU back to ~0.85% |

---

## Reflection

**Why use RED method first, then USE method?**

RED measures the service from the *user's perspective* — whether requests are completing successfully. USE measures *resource health* from the infrastructure's perspective. Starting with RED quickly confirms there is an impact to users (the "what"), then USE narrows down which resource is the bottleneck (the "why"). If you start with USE, you may investigate resources that are perfectly healthy while missing the user-visible symptom.

**How did correlation help identify the root cause?**

The CPU spike at 11:05 preceded the unhealthy event at 11:25 by exactly 20 minutes — matching a typical ALB unhealthy threshold (2 consecutive failed probes with a 10-second interval and a 10-second grace period). The correlation between CPU peak and the HealthyHostCount drop provided the causal link: the application became briefly unresponsive under CPU load, failed health checks, and was removed from rotation.

**What is the difference between immediate and long-term fixes?**

The immediate fix reduces blast radius *right now* — loosening health check thresholds so a brief spike doesn't trigger a full cutoff. The long-term fix removes the root cause — making the application resilient to CPU spikes through proper resource sizing and graceful handling under load.

**Why write RCA even after the issue is resolved?**

To prevent recurrence. Without documentation, the same misconfiguration will trigger the same failure during the next traffic spike. The RCA captures the evidence, causal chain, and corrective actions so the team can act before the next incident rather than after.

**How do you determine severity (P0, P1, P2)?**

By impact to users and revenue: P0 = complete outage affecting all users; P1 = major degradation (partial outage, elevated errors, significant latency) affecting a large percentage of users; P2 = minor degradation visible to a subset of users. This incident was **P1** — 100% of traffic was dropped but duration was ~5 minutes with no data loss.

---

## Repository Structure

```
ce-lab-system-diagnosis-rca/
├── README.md                          ← This file
├── rca/
│   ├── root-cause-analysis.md         ← Complete RCA document
│   ├── investigation-notes.md         ← Step-by-step investigation process
│   ├── lessons-learned.md             ← Technical, process, and cultural lessons
│   └── evidence/                      ← CloudWatch data and metric exports
│       ├── 01-healthy-host-count.png  ← HealthyHostCount drop to 0 at 11:25
│       ├── 02-cpu-utilization-a.png   ← CPUUtilization output (normal range)
│       ├── 02-cpu-utilization-b.png   ← CPUUtilization output (12.35% spike)
│       ├── 03-request-count.png       ← RequestCount zero during outage
│       ├── 04-target-response-time.png← TargetResponseTime (normal on served requests)
│       ├── healthy-host-count.json    ← Raw CloudWatch datapoints
│       ├── cpu-utilization.json       ← Raw CloudWatch datapoints
│       └── request-count.json         ← Raw CloudWatch datapoints
├── analysis/
│   ├── red-method-analysis.md         ← RED method findings
│   ├── use-method-analysis.md         ← USE method findings
│   └── correlation-analysis.md        ← Cross-signal patterns
├── proposals/
│   ├── immediate-fix.md               ← Quick mitigation
│   ├── long-term-fix.md               ← Permanent solution
│   └── prevention.md                  ← How to prevent recurrence
└── screenshots/                       ← Additional supporting screenshots
```
