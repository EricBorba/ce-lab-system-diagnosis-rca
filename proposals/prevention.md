# Prevention Plan

## How to Prevent Recurrence

### 1. Monitoring — Alert before users notice

**Add `HealthyHostCount` alarm (immediate):**
```bash
aws cloudwatch put-metric-alarm \
  --alarm-name "web-tier-unhealthy-target" \
  --namespace AWS/ApplicationELB \
  --metric-name HealthyHostCount \
  --dimensions \
    Name=LoadBalancer,Value=app/web-tier-alb/b61a5b09eafd99bd \
    Name=TargetGroup,Value=targetgroup/web-tier-tg/c62f830dab33fdae \
  --statistic Minimum --period 60 \
  --evaluation-periods 1 --threshold 1 \
  --comparison-operator LessThanThreshold \
  --region us-east-1
```

**Add CPU credit balance alarm (for t3 instances):**
```bash
aws cloudwatch put-metric-alarm \
  --alarm-name "web-tier-cpu-credit-low" \
  --namespace AWS/EC2 \
  --metric-name CPUCreditBalance \
  --dimensions Name=InstanceId,Value=i-0e4de893b42283cce \
  --statistic Average --period 300 \
  --evaluation-periods 2 --threshold 20 \
  --comparison-operator LessThanThreshold \
  --region us-east-1
```

**Fix CloudWatch Agent memory metrics:**
- SSH into instance and verify `amazon-cloudwatch-agent` is collecting `mem_used_percent`
- Confirm correct namespace and dimension names match the dashboard queries

### 2. Redundancy — Remove the single point of failure

- **Minimum 2 instances** in the target group at all times (see `long-term-fix.md`)
- Deploy across **2 availability zones** (us-east-1a and us-east-1b)
- Configure ASG health check type = ELB (not EC2) so ALB health drives scaling decisions

### 3. Health Check Tuning — Tolerate brief bursts

Apply the health check changes from `immediate-fix.md`:
- Timeout: 10s (was 5s)
- Unhealthy threshold: 3 (was 2)
- This prevents a single slow health probe from starting the failure clock

### 4. Load Testing — Validate capacity before problems occur

Run load tests quarterly and before any infrastructure changes:

```bash
# Install ab (Apache Benchmark) or use hey
# Simulate 3x normal traffic for 5 minutes
hey -n 9000 -c 50 -z 5m http://<alb-dns>/health

# What to watch during the test:
# - HealthyHostCount stays at 1 (or min target count)
# - CPUUtilization stays below 70%
# - CPUCreditBalance doesn't drop below 20
# - TargetResponseTime stays below 100ms average
```

### 5. Capacity Planning — Know limits before you hit them

| Metric | Current | Warning Threshold | Action |
|---|---|---|---|
| CPU avg | ~0.85% | >50% sustained | Upgrade or scale out |
| CPU peak | 12.35% (incident) | >30% for 5min | Investigate cause |
| Request rate | ~5 req/min | >100 req/min (20x) | Scale out |
| Memory | Unknown | >80% | Upgrade instance memory |
| HealthyHostCount | 1 | <min target count | Page on-call immediately |

### 6. Runbook for This Incident Type

If `HealthyHostCount` drops to 0 again:

1. Check `CPUUtilization` — is there a spike?
2. SSH to instance: `systemctl status flask-app` — is the process running?
3. Test health endpoint directly: `curl http://<instance-private-ip>:5000/health`
4. If app is stuck: `sudo systemctl restart flask-app`
5. If CPU is pegged: identify the process (`top`, `htop`) and kill if rogue
6. If instance is unreachable: launch a new instance from AMI and register in target group
7. After recovery: open incident, run RED/USE analysis, write RCA within 24 hours
