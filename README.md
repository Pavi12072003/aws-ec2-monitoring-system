# AWS EC2 Monitoring & Alert System

A cloud infrastructure project demonstrating real-time monitoring and automated alerting using Amazon Web Services (AWS). This architecture tracks server CPU utilization and triggers warning alerts immediately when thresholds are crossed.

## 🚀 Architecture Diagram
```text
EC2 Instance (Apache Web Server)

     |
CloudWatch (Metric Monitoring)
     |
Alarm (Threshold > 70%)

     |
SNS (Simple Notification Service)
     |
Email Notification Alerts
```

## 🛠️ Tech Stack & Skills Learned
* **Cloud Platform:** AWS (EC2, CloudWatch, SNS, Security Groups)
* **Operating System:** Amazon Linux 2023
* **Web Server:** Apache HTTP Server (`httpd`)
* **Tooling:** Linux Bash Commands, SSH Client configuration

---

## 📸 Project Milestones

### Phase 1 & 2: EC2 Deployment & Web Server Verification
Launched an Amazon Linux 2023 EC2 instance, updated firewall rules via Security Groups (Port 22 & 80), and deployed a live Apache web application.
![Web Server Live](ec2-instance.png.jpeg)

### Phase 3: Amazon SNS Notification Channel
Created a standard SNS topic (`EC2Alerts`) and bound an email communication channel subscription to handle infrastructure threshold broadcasts.
![SNS Topic Setup](sns-topic.jpeg)

### Phase 4: CloudWatch Alarm Rule Configuration
Built a static CloudWatch metric rule to scan target infrastructure metrics (`CPUUtilization`) on a 1-minute tracking period, setting a stress flag threshold at > 70%.
![CloudWatch Alarm Creation](cloudwatch-alarm.jpeg)

### Phase 5: Stress Testing & Metric Alarm Triggering
Connected via laptop terminal and initiated heavy multi-core background tasks using Linux loop pipelines. CloudWatch successfully logged the spike up to 99.9% CPU load and flagged the system status as "In Alarm".
![CloudWatch Spiked In Alarm](email-alert.jpeg)

---

## 🧹 Cleanup & System Shutdown
To maintain infrastructure budget constraints and prevent server crashes, stress tasks were safely terminated using process management signals:
```bash
pkill yes
```
