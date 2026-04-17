# 📊 AWS EC2 Monitoring with CloudWatch Agent

## 📌 Overview

This project demonstrates how to monitor **CPU Utilization, Disk Usage, and Memory Usage** of an EC2 instance using **Amazon CloudWatch**.

It also includes setting up **CloudWatch Alarms** to trigger notifications when resource usage crosses defined thresholds.

---

## 🚀 Features

* Monitor CPU utilization (default EC2 metric)
* Monitor Disk usage using CloudWatch Agent
* Monitor Memory usage using CloudWatch Agent
* Create alarms for:

  * CPU Utilization
  * Disk Usage
  * Memory Usage
* Trigger alerts when thresholds are breached

---

## 🏗️ Architecture

EC2 Instance → CloudWatch Agent → CloudWatch Metrics → CloudWatch Alarms → Notifications (SNS)

---

## ⚙️ Prerequisites

* AWS Account
* Running EC2 instance (Amazon Linux)
* IAM Role attached with permissions:

  * `CloudWatchAgentServerPolicy`

---

## 🧩 Step 1: Install CloudWatch Agent

```bash
sudo yum install amazon-cloudwatch-agent -y
```

---

## 🧾 Step 2: Configure CloudWatch Agent

Create/Edit config file:

```bash
sudo nano /opt/aws/amazon-cloudwatch-agent/bin/config.json
```

### Sample Configuration:

```json
{
  "agent": {
    "metrics_collection_interval": 60,
    "run_as_user": "cwagent"
  },
  "metrics": {
    "append_dimensions": {
      "InstanceId": "${aws:InstanceId}"
    },
    "metrics_collected": {
      "disk": {
        "measurement": ["used_percent"],
        "resources": ["*"],
        "metrics_collection_interval": 60
      },
      "mem": {
        "measurement": ["mem_used_percent"],
        "metrics_collection_interval": 60
      }
    }
  }
}
```

---

## ▶️ Step 3: Start CloudWatch Agent

```bash
sudo systemctl enable amazon-cloudwatch-agent
sudo systemctl start amazon-cloudwatch-agent
```

---



## 📊 Step 4: Verify Metrics

Go to:

**CloudWatch → Metrics → CWAgent**

Check:

* `disk_used_percent` (select path `/`)
* `mem_used_percent`

---

## 🚨 Step 5: Create Alarms

### 🔹 CPU Utilization Alarm

* Metric: EC2 → CPUUtilization
* Threshold: >50%
* Period: 1 minute
* Evaluation: 1 datapoint

---

### 🔹 Disk Usage Alarm

* Metric: CWAgent → disk_used_percent
* Dimension: path = `/`
* Threshold: > 40%

---

### 🔹 Memory Usage Alarm

* Metric: CWAgent → mem_used_percent
* Threshold: > 50%

---

## 🔔 Step 6: Configure Notifications

* Create SNS Topic
* Subscribe email
* Attach SNS to alarms

---

## 🧪 Step 7: Testing

### CPU Stress

```bash
sudo yum install stress -y
stress --cpu 4 --timeout 180
```

---

### Disk Stress

```bash
fallocate -l 2G ~/testfile
```

---

### Memory Stress

```bash
stress --vm 2 --vm-bytes 256M --timeout 120
```

---

## 📸 Screenshots

### 🚨 CPU Alarm

#### 📧 Email Notification

![CPU Email Alert](image/cpu-email.png)

#### 📊 Dashboard View

<img src="images/cpu-dashboard.png" width="600"/>

---

### 🚨 Memory Alarm

#### 📧 Email Notification

<img src="images/memory-email.png" width="600"/>

#### 📊 Dashboard View

<img src="images/memory-dashboard.png" width="600"/>

---

### 🚨 Disk Usage Alarm

#### 📧 Email Notification

<img src="images/disk-email.png" width="600"/>

#### 📊 Dashboard View

<img src="images/disk-dashboard.png" width="600"/>


## ⏱ Expected Behavior

* Metrics visible in 1–2 minutes
* Alarm state changes:

  * OK → ALARM when threshold exceeded

---

## ⚠️ Troubleshooting

### Metrics not showing

* Restart agent:

```bash
sudo systemctl restart amazon-cloudwatch-agent
```

### Disk metric showing 0

* Ensure correct dimension:

  * path = `/`

### Alarm not triggering

* Check:

  * Period = 60 seconds
  * Evaluation = 1 datapoint

---

## 🧠 Key Learnings

* EC2 provides CPU metrics by default
* Disk & Memory require CloudWatch Agent
* Correct metric dimensions are critical
* CloudWatch works best with 60-second intervals

---

## 📎 Conclusion

This setup enables real-time monitoring and alerting for EC2 resources, helping ensure system reliability and proactive issue detection.
