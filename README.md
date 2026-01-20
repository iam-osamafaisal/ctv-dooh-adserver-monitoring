# CTV / DOOH Ad Server Monitoring
This project simulates a simple CTV / DOOH ad server hosted on AWS EC2 and demonstrates monitoring using AWS CloudWatch.
📊 CTV / DOOH Ad Server Monitoring using AWS CloudWatch
## Project Overview

This project demonstrates a simple monitoring setup for a simulated CTV / DOOH advertising ad server using AWS services.
A lightweight Nginx server hosted on EC2 acts as an ad server, while AWS CloudWatch is used to monitor traffic, CPU usage, and server health during simulated ad request load.

This project focuses on monitoring, reliability, and observability, which are critical in real-time advertising systems.

## 🧰 Tools & Technologies
- EC2 (Ubuntu)
- Nginx (Ad Server)
- AWS CloudWatch (Monitoring)

⚙️ Setup Steps
1️⃣ Launch EC2 Instance
- Ubuntu 20.04
- Instance type: t2.micro
- Open port 80 (HTTP) in security group

## 📈 Monitoring & Observability (MAIN PART)
🔍 Metrics Monitored
- CPUUtilization
- NetworkIn / NetworkOut
- Instance Status Check

## 🚦 Traffic Simulation (CTV / DOOH Requests)
while true
do
  curl http://localhost
done
This simulates continuous ad requests similar to real CTV / DOOH devices.

## 🧠 Real-World CTV / DOOH Use Case

In real-world CTV and DOOH advertising platforms:
 - Thousands of screens request ads in real time
 - High availability and low latency are critical
 - Monitoring helps detect traffic spikes, failures, and performance issues

🔗 Author
Osama Faisal
Cloud / DevOps Enthusiast

This project simulates that behavior and demonstrates how monitoring ensures ad delivery reliability.


