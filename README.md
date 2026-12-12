
# Amazon CloudWatch CPU Monitoring & SNS Email Alerting

## Project Overview

This project demonstrates EC2 CPU utilization monitoring using Amazon CloudWatch and configuring SNS email notifications when CPU utilization exceeds a specified threshold.

## AWS Services Used

- Amazon EC2
- Amazon CloudWatch
- Amazon SNS
- Amazon Linux 2023


## Architecture

The following diagram illustrates the workflow of the project.

![CloudWatch CPU Monitoring Architecture](screenshots/architecture.png)

### Workflow

1. EC2 generates CPU utilization metrics.
2. CloudWatch collects CPU metrics.
3. CloudWatch Alarm checks whether CPU utilization reaches 70%.
4. When the threshold is breached, CloudWatch triggers SNS.
5. SNS is configured to send an email notification.


## Implementation Steps

1. Launched an Amazon Linux 2023 EC2 instance.
2. Created an SNS Standard topic named CloudWatch-CPU-Alerts.
3. Configured an email subscription.
4. Created a CloudWatch alarm named High-CPU-Alarm-Lab.
5. Configured CPUUtilization monitoring with a 70% threshold.
6. Installed stress-ng on the EC2 instance.
7. Generated CPU load for testing.
8. Monitored alarm state transitions in CloudWatch.
9. Cleaned up AWS resources.

## CloudWatch Alarm Configuration

| Setting | Value |
|---|---|
| Metric | CPUUtilization |
| Statistic | Average |
| Period | 1 minute |
| Threshold | 70% |
| Condition | Greater than or equal |
| Alarm | High-CPU-Alarm-Lab |
| SNS Topic | CloudWatch-CPU-Alerts |
| Region | us-east-1 |

## CPU Stress Testing

Install stress-ng:

```bash
sudo dnf install -y stress-ng
```

Check CPU cores:

```bash
nproc
```

Monitor CPU:

```bash
top
```

Generate CPU load:

```bash
stress-ng --cpu $(nproc) --timeout 180s &
```

Check stress-ng process:

```bash
pgrep -a stress-ng
```

## Testing Results

- Successfully generated high CPU utilization.
- CloudWatch detected CPU utilization above 70%.
- Alarm transitioned from OK to ALARM.
- Alarm subsequently returned to OK.
- SNS email notification was not received during the lab.

## Screenshots

See the screenshots folder for CloudWatch monitoring evidence and an illustrative SNS email mockup.

## Cleanup

- Terminated the EC2 instance.
- Deleted the CloudWatch alarm.
- Deleted the SNS topic.

## Learning Outcomes

- Understanding Amazon CloudWatch.
- Monitoring EC2 CPU utilization.
- Creating CloudWatch alarms.
- Configuring SNS email subscriptions.
- Generating CPU load using stress-ng.
- Understanding alarm state transitions.
