# AWS CloudWatch CPU Monitoring & SNS Email Alerting

## Project Overview

This project demonstrates how to monitor an Amazon EC2 instance's CPU utilization using **Amazon CloudWatch** and receive email notifications through **Amazon SNS (Simple Notification Service)** when CPU usage reaches a configured threshold.

The lab uses an Amazon Linux 2023 EC2 instance and a CloudWatch metric alarm configured to trigger when average CPU utilization is **70% or higher for one 1-minute datapoint**.

## Architecture

```text
Amazon EC2 Instance
        |
        | Publishes CPUUtilization metric
        v
Amazon CloudWatch Alarm
        |
        | CPU utilization >= 70%
        v
Amazon SNS Topic
        |
        | Email notification
        v
Subscribed Email Inbox
```

## AWS Services Used

- **Amazon EC2** – Hosts the Linux instance whose CPU usage is monitored.
- **Amazon CloudWatch** – Collects and evaluates the EC2 `CPUUtilization` metric.
- **Amazon SNS** – Sends email notifications when the alarm enters the ALARM state.
- **EC2 Instance Connect** – Provides browser-based terminal access to the instance.
- **stress-ng** – Generates CPU load to test the alarm.

## Configuration

| Component | Configuration |
|---|---|
| AWS Region | US East (N. Virginia) – `us-east-1` |
| EC2 instance name | `CloudWatch-Lab-Server` |
| Operating system | Amazon Linux 2023 |
| Instance type | `t3.micro` |
| CloudWatch metric | `CPUUtilization` |
| Statistic | Average |
| Evaluation period | 1 minute |
| Alarm condition | CPU utilization >= 70% |
| Datapoints to alarm | 1 out of 1 |
| CloudWatch alarm name | `High-CPU-Alarm-Lab` |
| SNS topic name | `CloudWatch-CPU-Alerts` |
| SNS subscription protocol | Email |

> **Note:** EC2 basic monitoring generally publishes metrics at 5-minute intervals. If a 1-minute alarm period is required for this lab, enable EC2 Detailed Monitoring. Detailed Monitoring may incur additional AWS charges.

## Implementation Steps

### 1. Launch an EC2 Instance

1. Open the AWS Management Console and select the `us-east-1` region.
2. Navigate to **EC2 → Instances → Launch instances**.
3. Set the instance name to `CloudWatch-Lab-Server`.
4. Select **Amazon Linux 2023**.
5. Select instance type `t3.micro` (or another suitable instance type available to you).
6. Select or create a key pair.
7. Configure network access. Allow SSH only from a trusted IP address if SSH access is required.
8. Launch the instance and wait until it is running and its status checks pass.

### 2. Create an SNS Topic and Email Subscription

1. Open **Amazon SNS → Topics → Create topic**.
2. Select **Standard** as the topic type.
3. Enter the topic name `CloudWatch-CPU-Alerts`.
4. Create the topic.
5. Open the topic and select **Create subscription**.
6. Set the protocol to **Email** and enter an email address you can access.
7. Create the subscription.
8. Open the AWS subscription confirmation email and select **Confirm subscription**.
9. Verify that the subscription status is **Confirmed**.

### 3. Create the CloudWatch CPU Alarm

1. Open **CloudWatch → Alarms → All alarms → Create alarm**.
2. Select the metric **EC2 → Per-Instance Metrics**.
3. Find the EC2 instance and select `CPUUtilization`.
4. Configure the metric:
   - Statistic: `Average`
   - Period: `1 minute`
   - Threshold type: `Static`
   - Alarm condition: `Greater/Equal (>=)`
   - Threshold: `70`
   - Datapoints to alarm: `1 out of 1`
5. Under alarm actions, select **In alarm**.
6. Choose the existing SNS topic `CloudWatch-CPU-Alerts`.
7. Name the alarm `High-CPU-Alarm-Lab`.
8. Create the alarm.

### 4. Connect to the EC2 Instance

1. Navigate to **EC2 → Instances**.
2. Select `CloudWatch-Lab-Server`.
3. Choose **Connect → EC2 Instance Connect → Connect**.

### 5. Install stress-ng

Run the following command in the EC2 terminal:

```bash
sudo dnf install -y stress-ng
```

Check the current CPU activity:

```bash
top
```

Press `q` to exit the `top` display.

### 6. Generate CPU Load

Run a CPU stress test across the available CPU cores for three minutes:

```bash
stress-ng --cpu $(nproc) --timeout 180s &
```

Monitor CPU usage:

```bash
top
```

The CPU utilization should rise while the stress test is running. The process stops automatically after 180 seconds.

### 7. Verify the CloudWatch Alarm and Email

1. Return to **CloudWatch → Alarms → All alarms**.
2. Refresh the alarm page and inspect `High-CPU-Alarm-Lab`.
3. When CPU utilization reaches or exceeds 70% for the configured evaluation datapoint, the alarm should enter the **ALARM** state.
4. Check the subscribed email inbox for an AWS SNS notification.
5. After the stress test ends and CloudWatch receives qualifying lower CPU datapoints, the alarm should return to **OK**.

## Test Result

The lab was successfully tested. The CloudWatch alarm entered the **ALARM** state and an SNS email notification was received.

The notification reported that the CPU utilization datapoint was approximately **99.995%**, which exceeded the configured **70%** threshold.

This confirms that:

- The EC2 CPU metric was being received by CloudWatch.
- The CloudWatch alarm evaluated the configured threshold.
- The alarm transitioned from `OK` to `ALARM`.
- The SNS topic delivered an email notification to the confirmed subscriber.

## Screenshots

Add your screenshots to a folder named `screenshots` in the repository, using these filenames (or update the paths below to match your filenames).

| Screenshot | Description |
|---|---|
| `screenshots/01-sns-subscription-confirmation.png` | SNS email subscription confirmation |
| `screenshots/02-cloudwatch-alarm-email.png` | Email notification after the alarm was triggered |
| `screenshots/03-cloudwatch-alarm-state.png` | CloudWatch alarm showing the ALARM state |
| `screenshots/04-ec2-instance-running.png` | EC2 instance running and passing status checks |
| `screenshots/05-sns-topic.png` | SNS topic created for CPU alerts |

### SNS Subscription Confirmation

![SNS subscription confirmation](screenshots/01-sns-subscription-confirmation.png)

### CloudWatch Alarm Email

![CloudWatch alarm email](screenshots/02-cloudwatch-alarm-email.png)

### CloudWatch Alarm State

![CloudWatch alarm state](screenshots/03-cloudwatch-alarm-state.png)

### EC2 Instance

![EC2 instance running](screenshots/04-ec2-instance-running.png)

### SNS Topic

![SNS topic](screenshots/05-sns-topic.png)

## Cleanup

To avoid ongoing AWS charges, remove the resources created for this lab when they are no longer needed:

1. **EC2:** Terminate `CloudWatch-Lab-Server`.
2. **CloudWatch:** Delete `High-CPU-Alarm-Lab`.
3. **SNS:** Delete `CloudWatch-CPU-Alerts` and its subscription if it remains.

Also review any other resources created during the exercise, such as EBS volumes or Elastic IP addresses, and remove unused billable resources.

## Key Learnings

- Launching and connecting to an Amazon EC2 Linux instance.
- Creating an SNS topic and confirming an email subscription.
- Monitoring EC2 metrics with Amazon CloudWatch.
- Configuring a threshold-based CloudWatch alarm.
- Generating test CPU load with `stress-ng`.
- Verifying alarm state changes and SNS email notifications.
- Cleaning up AWS resources after a lab.

---

**Project:** AWS CloudWatch CPU Monitoring & SNS Email Alerting  
**Environment:** AWS Management Console, Amazon Linux 2023  
**Region:** `us-east-1`
