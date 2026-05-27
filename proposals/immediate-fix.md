# Immediate Fix Proposal

## Problem

ALB health check configuration is too sensitive for a t3.micro burstable instance. A brief CPU spike (12.35% max, lasting ~15 minutes) was enough to cause the ALB to declare the target unhealthy and drop all traffic for ~5 minutes.

## Solution

Increase health check tolerance so that brief CPU bursts don't trigger an immediate unhealthy declaration. Two changes:

1. **Increase timeout:** Give the app more time to respond to probes under load
2. **Increase unhealthy threshold:** Require more consecutive failures before declaring unhealthy

## Implementation

```bash
# Get current target group configuration
aws elbv2 describe-target-groups \
  --target-group-arns arn:aws:elasticloadbalancing:us-east-1:871939031886:targetgroup/web-tier-tg/c62f830dab33fdae \
  --region us-east-1

# Apply more tolerant health check settings
aws elbv2 modify-target-group \
  --target-group-arn arn:aws:elasticloadbalancing:us-east-1:871939031886:targetgroup/web-tier-tg/c62f830dab33fdae \
  --health-check-interval-seconds 30 \
  --health-check-timeout-seconds 10 \
  --healthy-threshold-count 2 \
  --unhealthy-threshold-count 3 \
  --region us-east-1
```

**Changes:**
- Timeout: 5s → **10s** (gives Flask more time to respond under CPU load)
- Unhealthy threshold: 2 → **3** consecutive failures (requires 90s of failures vs 60s)

Also add a CloudWatch alarm to alert on future health check failures:

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name "web-tier-unhealthy-target" \
  --alarm-description "ALB target became unhealthy" \
  --namespace AWS/ApplicationELB \
  --metric-name HealthyHostCount \
  --dimensions \
    Name=LoadBalancer,Value=app/web-tier-alb/b61a5b09eafd99bd \
    Name=TargetGroup,Value=targetgroup/web-tier-tg/c62f830dab33fdae \
  --statistic Minimum \
  --period 60 \
  --evaluation-periods 1 \
  --threshold 1 \
  --comparison-operator LessThanThreshold \
  --treat-missing-data breaching \
  --region us-east-1
```

## Verification

- Monitor `HealthyHostCount` during the next 24 hours
- Simulate a CPU burst (e.g. `stress --cpu 1 --timeout 30`) and confirm health checks do not fail
- Confirm alarm fires when HealthyHostCount < 1 by temporarily stopping the app

## Risk

Low — increasing timeout and threshold only makes the health checker *more tolerant*. It cannot introduce a new failure mode. The trade-off is that a genuinely crashed application will take slightly longer to be detected (90s vs 60s).

## Rollback

Revert to original values if needed:

```bash
aws elbv2 modify-target-group \
  --target-group-arn arn:aws:elasticloadbalancing:us-east-1:871939031886:targetgroup/web-tier-tg/c62f830dab33fdae \
  --health-check-timeout-seconds 5 \
  --unhealthy-threshold-count 2 \
  --region us-east-1
```
