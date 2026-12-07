# AWS Auto Scaling Group – Step Scaling Policy with SNS Notifications

## Objective

In this lab, we will configure an AWS EC2 Auto Scaling Group with a Step Scaling policy and Amazon SNS notifications.

We will configure automatic scaling based on CPU utilization and receive email notifications whenever instances are launched or terminated.

## Architecture

```text
                  CloudWatch
                 CPU Monitoring
                      |
                CloudWatch Alarm
                      |
                Step Scaling Policy
                      |
                Auto Scaling Group
                      |
             +--------+--------+
             |        |        |
            EC2      EC2      EC2
             |
       Scaling Events
             |
          Amazon SNS
             |
        Email Notification
```

## Prerequisites

- AWS Account
- An existing EC2 Launch Template
- An existing Auto Scaling Group
- An email address to receive notifications
- AWS Console access

## Step 1: Create an SNS Topic

1. Navigate to the AWS Management Console.
2. Search for **Simple Notification Service (SNS)**.
3. Select Topics from the left navigation pane.
4. Click Create topic.
5. Select Standard as the topic type.
6. Enter the topic name:

   `ASG-Notification-Topic`

7. Keep the default configuration.
8. Click Create topic.
9. Copy the Topic ARN.

## Step 2: Create an Email Subscription

1. Open the SNS topic created in the previous step.
2. Click Create subscription.
3. Select Email as the Protocol.
4. Enter your email address as the Endpoint.
5. Click Create subscription.
6. Open your email inbox.
7. Find the confirmation email from AWS.
8. Click Confirm subscription.

**Note:** The subscription must be confirmed before SNS can deliver email notifications.

## Step 3: Configure SNS Notifications for ASG Events

1. Navigate to the EC2 Dashboard.
2. Select Auto Scaling Groups.
3. Select your existing Auto Scaling Group.
4. Open the Activity tab.
5. Find Activity notifications.
6. Click Create notification.
7. Select the SNS topic:

   `ASG-Notification-Topic`

8. Select the following event types:
   - Instance launch
   - Instance launch failure
   - Instance termination
   - Instance termination failure

9. Click Create.

**Expected Result:**

SNS will send email notifications whenever the selected Auto Scaling events occur.

## Step 4: Create a CloudWatch Alarm for CPU Utilization

1. Navigate to Amazon CloudWatch.
2. Select Alarms → All alarms.
3. Click Create alarm.
4. Click Select metric.
5. Select EC2.
6. Select By Auto Scaling Group.
7. Find your Auto Scaling Group.
8. Select CPUUtilization.
9. Click Select metric.

### Configure Metric and Conditions

10. Set the following configuration:

| Configuration | Value |
|---|---|
| Statistic | Average |
| Period | 1 minute |
| Threshold type | Static |
| Condition | Greater than or equal to |
| Threshold | 50% |

11. Under Additional configuration, configure the evaluation periods as required for the lab.
12. Click Next.

### Configure SNS Notification

13. Under Notification, select In alarm.
14. Select Send a notification to an SNS topic.
15. Choose the existing topic:

    `ASG-Notification-Topic`

16. Click Next.
17. Enter the alarm name:

    `ASG-High-CPU-Alarm`

18. Click Create alarm.

## Step 5: Create a Step Scaling Policy

1. Navigate to EC2 → Auto Scaling Groups.
2. Select your Auto Scaling Group.
3. Open the Automatic scaling tab.
4. Find Dynamic scaling policies.
5. Click Create dynamic scaling policy.
6. Configure the following:

| Configuration | Value |
|---|---|
| Policy name | ASG-Step-Scale-Out |
| Policy type | Step scaling |
| CloudWatch alarm | ASG-High-CPU-Alarm |
| Adjustment type | Change in capacity |

### Configure Step Adjustments

Configure the scaling adjustments based on how much CPU utilization exceeds the alarm threshold.

| Metric breach above threshold | Scaling adjustment |
|---|---|
| 0 to 10 percentage points | Add 1 instance |
| 10 to 20 percentage points | Add 2 instances |
| 20 or more percentage points | Add 3 instances |

7. Configure the instance warmup period if required.
8. Click Create.

**Example:**

If the CloudWatch alarm threshold is 50%:

- CPU utilization reaches 55% → Add 1 instance.
- CPU utilization reaches 65% → Add 2 instances.
- CPU utilization reaches 75% → Add 3 instances.

The scaling policy selects the adjustment based on the size of the alarm breach.

## Step 6: Generate CPU Load

To test automatic scaling, connect to one of the EC2 instances using SSH.

Install the stress utility:

```bash
sudo yum install stress -y
```

For Amazon Linux 2023, if the package is unavailable, use an appropriate stress utility from an enabled repository.

Generate CPU load:

```bash
stress --cpu 2 --timeout 600
```

This command generates CPU load using two workers for 600 seconds.

Monitor CPU utilization using CloudWatch.

**Expected Result:**

1. CPU utilization increases.
2. CloudWatch detects the threshold breach.
3. The CloudWatch alarm enters the ALARM state.
4. The Step Scaling policy gets triggered.
5. Auto Scaling launches additional EC2 instances.
6. SNS sends an email notification about the instance launch event.

## Step 7: Verify Auto Scaling Activities

1. Navigate to EC2 → Auto Scaling Groups.
2. Select your Auto Scaling Group.
3. Open the Activity tab.
4. Review the scaling activities.

You should see activities related to launching new EC2 instances.

You can also verify the instances under the Instance management tab.

## Step 8: Test Scale-In

1. Stop generating CPU load.
2. Wait for CPU utilization to decrease.
3. Observe the CloudWatch metric.

For automatic scale-in, create a separate scale-in CloudWatch alarm and a separate Step Scaling policy.

Example configuration:

| Configuration | Value |
|---|---|
| Alarm threshold | CPU less than or equal to 30% |
| Policy type | Step scaling |
| Adjustment type | Change in capacity |
| Scaling adjustment | Remove 1 instance |

Associate the scale-in policy with the low CPU alarm.

Make sure the ASG minimum capacity allows scale-in.

**Expected Result:**

When CPU utilization remains below the configured threshold for the required evaluation periods, the scale-in policy removes an instance.

SNS sends an email notification about the instance termination event.

## Step 9: Verify SNS Email Notifications

Check your registered email address.

You should receive notifications for:

- Successful EC2 instance launch.
- Failed EC2 instance launch.
- Successful EC2 instance termination.
- Failed EC2 instance termination.

## Cleanup

To avoid unnecessary AWS charges:

1. Delete the CloudWatch alarms.
2. Delete the scaling policies.
3. Delete the Auto Scaling Group.
4. Delete the SNS subscription.
5. Delete the SNS topic.
6. Delete any unused Launch Templates and related resources.

## Conclusion

In this lab, we learned how to:

- Create an SNS topic and email subscription.
- Configure SNS notifications for Auto Scaling events.
- Monitor CPU utilization using CloudWatch.
- Create CloudWatch alarms.
- Configure Step Scaling policies.
- Automatically scale out and scale in EC2 instances.
- Receive email notifications when Auto Scaling events occur.
