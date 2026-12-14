
# Implementation of Secure Reverse Proxy and Load Balancing Using NGINX

A cloud-based deployment project demonstrating NGINX reverse proxy, load balancing, HTTPS/TLS security, application monitoring and performance testing on AWS EC2.

---

## Table of Contents

1. Project Overview
2. Objectives
3. Technologies Used
4. System Architecture
5. Project Implementation
6. Performance Testing
7. Monitoring and Alerting
8. Screenshots
9. Project Structure
10. Source Project & Credits
11. Learning Outcomes
12. Future Scope

---

## 1. Project Overview

Traditional web architectures may expose backend application servers directly to clients, creating security risks and making traffic management difficult.

This project implements NGINX as a reverse proxy and load balancer on an AWS EC2 instance. NGINX acts as the single public entry point, forwarding incoming client requests to two backend Node.js application instances running on separate ports.

The deployment includes HTTPS using Let's Encrypt SSL/TLS certificates, Prometheus for application-level metrics, Apache JMeter for performance testing, and AWS CloudWatch with SNS for monitoring and email notifications.

The project focuses on understanding and implementing cloud deployment, networking, reverse proxy architecture, load balancing, security and monitoring.

## 2. Objectives

- Configure NGINX as a reverse proxy for backend application servers.
- Implement load balancing across multiple backend instances.
- Secure client-server communication using HTTPS and SSL/TLS.
- Deploy the application infrastructure on AWS EC2.
- Monitor application metrics and server performance.
- Perform load testing using Apache JMeter.
- Configure CloudWatch alarms and SNS email notifications.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| AWS EC2 | Cloud hosting and deployment |
| Ubuntu Linux | Server operating system |
| NGINX | Reverse proxy and load balancer |
| Node.js | Backend application runtime |
| Express.js | Backend server and metrics endpoint |
| HTML, CSS, JavaScript | Shoe Store frontend |
| DuckDNS | Domain name configuration |
| Let's Encrypt & Certbot | HTTPS/TLS certificates |
| Prometheus | Application metrics collection |
| Apache JMeter | Load and performance testing |
| AWS CloudWatch | EC2 monitoring and alarms |
| AWS SNS | Email alert notifications |

## 4. System Architecture

### Architecture Flow

<img width="750" height="492" alt="image" src="https://github.com/user-attachments/assets/7eb50cc2-01ab-46ec-b4eb-501efeebcef0" />



### Architecture Explanation

**Client:** Sends HTTP/HTTPS requests to access the Shoe Store web application.

**AWS EC2:** Hosts the NGINX server and two backend application instances.

**NGINX Reverse Proxy:** Receives incoming client requests and forwards them to the backend servers without exposing the backend ports publicly.

**Load Balancer:** Distributes incoming requests between the two backend instances.

**Backend Servers:** Process requests and return application responses.

**HTTPS/TLS:** Secures communication between the browser and the NGINX entry point.

## 5. Project Implementation

### 5.1 AWS EC2 Deployment

- Launched an AWS EC2 instance using Ubuntu 26.04 LTS.
- Instance type: t3.micro.
- Configured security groups to allow SSH access only from my IP address.
- Configured HTTP (Port 80) and HTTPS (Port 443) access.
- Connected to the instance through SSH and configured the Linux environment.

### 5.2 Application Deployment

- Used an existing open-source Shoe Store frontend template.
- Configured the Node.js application environment.
- Ran two backend application instances on ports 3000 and 3001.
- Deployed the application on the AWS EC2 instance.

### 5.3 NGINX Reverse Proxy Configuration

- Installed and configured NGINX on Ubuntu.
- Configured NGINX as the public entry point for incoming requests.
- Created upstream configurations for the two backend instances.
- Forwarded client requests to the appropriate backend services.
- Used NGINX access logs to verify request handling.

### 5.4 Load Balancing

- Configured two backend instances using NGINX upstream configuration.
- Distributed incoming requests across both backend instances.
- Analysed NGINX access logs to verify request distribution.

**Observed Result:** Out of 18 sampled requests, 9 requests were served by each backend, showing a 50:50 distribution in the sampled logs.

### 5.5 HTTPS and SSL/TLS Configuration

- Configured a DuckDNS domain pointing to the EC2 public IP.
- Used Let's Encrypt to obtain an SSL/TLS certificate.
- Installed and configured Certbot for certificate deployment.
- Configured HTTP-to-HTTPS redirection.
- Verified secure website access through HTTPS.

**Deployed Website:** https://shoestore-smd.duckdns.org

### 5.6 Application Monitoring Using Prometheus

- Integrated Prometheus client instrumentation into the Node.js application.
- Implemented application metrics for monitoring incoming requests and request duration.
- Configured Prometheus to collect metrics from both backend instances.
- Set the scrape interval to 15 seconds.
- Used Prometheus queries to analyse application request activity.

**Metrics Monitored:**
- Application request counter.
- Request duration.
- Backend application metrics.

### 5.7 Performance Testing Using Apache JMeter

- Created JMeter test configurations to generate concurrent requests.
- Tested the application with different thread counts.
- Analysed average response time, 90th-percentile response time, maximum response time, error percentage and throughput.
- Used the results to evaluate application behaviour under increasing loads.

## 6. Performance Testing Results

The following results were recorded during Apache JMeter testing.

| Threads | Samples | Avg (ms) | 90% (ms) | Max (ms) | Errors | Req/s |
|---:|---:|---:|---:|---:|---:|---:|
| 10 | 10 | 477 | 957 | 1931 | 0% | 1.1 |
| 50 | 50 | 783 | 2935 | 4616 | 0% | 2.6 |
| 100 | 100 | 437 | 1302 | 2821 | 0% | 3.3 |
| 200 | 200 | 144 | 144 | 1231 | 0% | 5.0 |
| 300 | 300 | 154 | 140 | 1580 | 0% | 7.0 |
| 1,000 | 1,000 | 469 | 638 | 5382 | 0% | 16.1 |
| 10,000 | 10,000 | 54 | 100 | 3135 | 0% | 83.2 |

**Observations:**

- All seven test runs recorded 0% errors under the configured JMeter success criteria.
- The highest recorded throughput was 83.2 requests/second.
- The 10,000-sample run recorded an average response time of 54 ms.
- Response times varied across test runs depending on the load and request handling.

## 7. AWS CloudWatch Monitoring and SNS Alerting

AWS CloudWatch was configured to monitor EC2 resource utilization and network activity.

**Monitoring Activities:**
- Monitored EC2 CPU utilization.
- Observed network traffic during load testing.
- Created CloudWatch CPU utilization alarms.
- Integrated an SNS topic for email notifications.

**Observed CPU Utilization:**

| Load Applied | EC2 CPU Utilization |
|---|---:|
| 50–300 threads | Approximately 1.5%–2.8% |
| 1,000-thread test | Peak approximately 4.2% |

**CloudWatch Alarm Configuration:**

- Main CPU alarm threshold: Greater than 70%.
- The main alarm remained in the OK state during the recorded tests.
- A separate demonstration alarm with a threshold greater than 4% changed from OK to ALARM.

**SNS Integration:**

Configured an SNS topic named `nginx-ec2-alerts` to receive CloudWatch alarm notifications.

The demonstration successfully verified the complete alert flow:

EC2 Metrics → CloudWatch Alarm → SNS Topic → Email Notification

The 4% threshold was used specifically to demonstrate alert generation.

## 8. Screenshots

Screenshots documenting the actual implementation and testing process are included in the repository showcasing the following.

### AWS EC2 Deployment
- EC2 instance running.
- Ubuntu SSH terminal.
- Security group configuration.

### NGINX Configuration and Reverse Proxy
- NGINX configuration.
- NGINX service status.
- Website accessed through NGINX.
- NGINX access logs showing backend request distribution.

### HTTPS/TLS Configuration
- Certbot certificate generation.
- HTTPS website with secure connection.

### Prometheus Monitoring
- Prometheus dashboard.
- Application request counter.
- Backend monitoring targets.

### Apache JMeter Testing
- JMeter test configuration.
- Aggregate Report.
- Performance testing results.

### AWS CloudWatch and SNS
- CPU utilization graph.
- CloudWatch alarm states.
- SNS email notification.

## 9. Project Structure

```text
nginx-reverse-proxy-load-balancing/
│
├── README.md
├── .gitignore
│
├── application/
│   ├── images/
│   ├── account.html
│   ├── cart.html
│   ├── index.html
│   ├── products.html
│   ├── products-details.html
│   ├── style.css
│   ├── server.js
│   ├── package.json
│   ├── package-lock.json
│   └── LICENSE
│
├── nginx-config/
│   └── [Actual NGINX configuration files]
│
├── monitoring/
│   └── prometheus.yml
│
├── screenshots/
│   ├── ec2-deployment/
│   ├── nginx/
│   ├── https/
│   ├── prometheus/
│   ├── jmeter/
│   └── cloudwatch-sns/
│
└── testing-results/
    ├── jmeter-test-plan.jmx
    └── jmeter-results.csv
```

Only files actually included in the repository are represented here. The JMeter files and configuration files should be added if available.

## 10. Source Project and Credits

The Shoe Store frontend used in this project is based on an existing open-source website template.

**Original Repository:**  
https://github.com/uakp98/shoe_store

**Original Author:** uakp98

**Original Project:** Shoe Store eCommerce Website Template

The original frontend template was used as the application for deployment and infrastructure testing. The AWS EC2 setup, NGINX reverse proxy and load balancing configuration, HTTPS/TLS deployment, Prometheus monitoring integration, JMeter testing and CloudWatch/SNS monitoring were implemented as part of this project.

The original project's LICENSE and applicable attribution notices are retained.

## 11. Learning Outcomes

- Hands-on experience deploying web applications on AWS EC2.
- Understanding Linux server administration and SSH connectivity.
- Practical implementation of NGINX reverse proxy and load balancing.
- Understanding HTTP, HTTPS, DNS and SSL/TLS.
- Application monitoring using Prometheus.
- Performance testing and analysis using Apache JMeter.
- EC2 monitoring and alert configuration using AWS CloudWatch.
- Email alert integration using AWS SNS.

## 12. Future Scope

- Visualize application-level metrics using Grafana.
- Deploy backend instances on separate EC2 servers.
- Implement backend health checks and failover testing.
- Integrate Docker for containerized deployment.
- Develop a CI/CD pipeline for automated deployment.
- Configure additional automated alerts for application performance and failures.

---

**Project Domain:** Cloud Computing | DevOps | Networking

**Primary Focus:** AWS Deployment, NGINX, Reverse Proxy, Load Balancing, HTTPS/TLS and Monitoring
