# Long-term Fix Proposal

## Problem

The current architecture has two structural weaknesses that turned a brief CPU spike into a full outage:

1. **Single instance** — one target in the target group means any health check failure = 100% outage
2. **t3.micro burstable instance** — CPU credits deplete under sustained load, causing unpredictable performance

## Solution

Eliminate the single point of failure with an Auto Scaling Group (ASG), and upgrade the instance type to non-burstable to remove CPU credit variability.

## Implementation

### Phase 1: Add a second instance (week 1)

Register a second EC2 instance in the `web-tier-tg` target group. Even manually adding one more target means a health check failure on one instance degrades to 50% capacity instead of 0%.

```bash
# Launch a second instance from same AMI
aws ec2 run-instances \
  --image-id <current-ami-id> \
  --instance-type t3.micro \
  --key-name <your-key> \
  --security-group-ids <sg-id> \
  --subnet-id <subnet-id> \
  --user-data file://userdata.sh \
  --region us-east-1

# Register in target group
aws elbv2 register-targets \
  --target-group-arn arn:aws:elasticloadbalancing:us-east-1:871939031886:targetgroup/web-tier-tg/c62f830dab33fdae \
  --targets Id=<new-instance-id> \
  --region us-east-1
```

### Phase 2: Auto Scaling Group (month 1)

Replace the manually managed instance with an ASG:

```bash
# Create launch template from current instance
aws ec2 create-launch-template \
  --launch-template-name web-tier-lt \
  --version-description "v1" \
  --launch-template-data '{
    "ImageId": "<ami-id>",
    "InstanceType": "t3.small",
    "KeyName": "<key-name>",
    "SecurityGroupIds": ["<sg-id>"],
    "UserData": "<base64-encoded-userdata>"
  }' \
  --region us-east-1

# Create ASG with min=2 for redundancy
aws autoscaling create-auto-scaling-group \
  --auto-scaling-group-name web-tier-asg \
  --launch-template "LaunchTemplateName=web-tier-lt,Version=1" \
  --min-size 2 \
  --max-size 4 \
  --desired-capacity 2 \
  --target-group-arns arn:aws:elasticloadbalancing:us-east-1:871939031886:targetgroup/web-tier-tg/c62f830dab33fdae \
  --availability-zones us-east-1a us-east-1b \
  --health-check-type ELB \
  --health-check-grace-period 60 \
  --region us-east-1
```

### Phase 3: Instance type upgrade (month 1)

Upgrade from `t3.micro` (burstable, 2 vCPU shared) to `t3.small` or `c5.large` (non-burstable).

| Type | vCPU | Memory | CPU Model | Monthly ~cost |
|---|---|---|---|---|
| t3.micro | 2 (burst) | 1 GB | Burstable | ~$8 |
| t3.small | 2 (burst) | 2 GB | Burstable | ~$16 |
| c5.large | 2 | 4 GB | Consistent | ~$62 |

Recommended: **t3.small** as a cost-effective step up. If CPU spikes persist, move to `c5.large`.

## Benefits

- **Min 2 instances:** Any single instance failure → 50% capacity, not 0%
- **ASG:** Automatically replaces unhealthy instances, scales with traffic
- **t3.small:** 2x memory, same CPU architecture — more headroom for Flask + CWAgent

## Testing Plan

1. Load test at 3x normal traffic (150 req/min) with 2-instance setup
2. Terminate one instance manually — confirm ALB routes to the remaining instance
3. Verify ASG launches a replacement within 2 minutes
4. Load test at 5x normal traffic — confirm no health check failures

## Monitoring

Add to CloudWatch dashboard:
- `ASGTotalInstances` — track scaling events
- `HealthyHostCount` per AZ — detect AZ-level failures
- `CPUCreditBalance` — alert when credits drop below 20 (preemptive warning for t3.small)
