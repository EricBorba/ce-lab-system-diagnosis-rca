# Lessons Learned

## Technical Lessons

1. **Monitor the health check path, not just the app:** The `/health` endpoint was not instrumented with response time metrics. A slow health probe looks identical to a passing one until the ALB threshold is crossed. Add a dedicated CloudWatch metric for `/health` latency.

2. **Burstable instances (t3) have a hidden failure mode:** t3.micro CPU credits deplete silently. A spike that looks small (12%) on a standard instance can be catastrophic on a burstable one with a depleted credit balance. Always monitor `CPUCreditBalance` alongside `CPUUtilization`.

3. **Use RED/USE together, in that order:** RED confirmed user impact immediately (zero requests). USE then pointed at the specific resource (CPU) that caused it. Running them in parallel or in reverse would have taken longer to reach the root cause.

4. **Correlation across signals is the real diagnostic tool:** No single metric told the whole story. The CPU spike alone looked minor. The HealthyHostCount drop alone looked like a network issue. Together, with a 20-minute lag that matched ALB probe behavior, they identified the exact causal chain.

5. **Zero 5XX errors ≠ zero impact:** Requests dropped at the ALB before reaching the app produce no `HTTPCode_Target_5XX_Count`. Always check `HTTPCode_ELB_5XX_Count` as well, and treat `HealthyHostCount = 0` as a critical signal regardless of error counts.

---

## Process Lessons

1. **No alert = discovered late:** This incident lasted ~5 minutes and was found retrospectively during dashboard review. An alarm on `HealthyHostCount < 1` would have paged within 60 seconds. Monitoring gaps are just delayed outages.

2. **Single-instance architectures need extra health check tolerance:** The immediate fix (increase timeout and threshold) should be part of the initial setup checklist for any single-target deployment, not a post-incident patch.

3. **RCA cadence matters:** Writing the RCA within 24 hours while the timeline is fresh produces better action items. Waiting longer means details blur and "we should fix this" becomes a vague backlog entry.

---

## Cultural Lessons

1. **Blameless RCAs focus on systems, not individuals:** The root cause here is a configuration gap (health check timeout) and an architecture gap (single target). Neither is a personal failure — both are system design decisions that can be improved.

2. **Document what you observe, not what you expect:** The memory metric gap (CWAgent not publishing) was discovered during this investigation. If the assumption was "memory is fine" without verification, a memory-related root cause would have been missed.

3. **Action items need owners and dates:** Each item in this RCA has a timeframe (immediate / short-term / long-term). Without that, lessons learned become a list of good intentions.

---

## What Would I Do Differently?

1. **Set up `HealthyHostCount` alarm before deploying** — a single-instance setup with no health alert is incomplete from day one.

2. **Configure a `/health` endpoint that responds even under CPU load** — use a separate lightweight thread or process for health checks so application CPU pressure doesn't starve the probe responder.

3. **Start with min 2 instances in the target group** — the cost difference between 1 and 2 t3.micro instances (~$8/month) is far less than the cost of a 5-minute full outage.

4. **Run a load test at deploy time** — even a 2-minute `hey -c 50` run would have revealed the health check sensitivity under CPU load before it happened in production.
