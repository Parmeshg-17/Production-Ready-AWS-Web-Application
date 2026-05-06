# 🚀 Production-Ready AWS Web Application

A production-style cloud infrastructure project built on **Amazon Web Services** demonstrating scalable, highly available, and monitored web application deployment using AWS services.

---

# 📌 Project Overview

This project showcases how to deploy a scalable web application infrastructure using:

* EC2 instances
* Auto Scaling Group
* Application Load Balancer
* VPC Networking
* S3 Storage
* CloudWatch Monitoring

The architecture follows real-world cloud engineering practices including security, scalability, and fault tolerance.

---

# 🏗️ Architecture

```text
User
 ↓
Application Load Balancer
 ↓
Auto Scaling Group
 ↓
EC2 Instances (Apache Web Server)
 ↓
S3 Bucket (Static Files)
 ↓
CloudWatch Monitoring & Alerts
```

---

# ⚙️ AWS Services Used

| Service                   | Purpose                    |
| ------------------------- | -------------------------- |
| VPC                       | Custom network environment |
| Public & Private Subnets  | Network segmentation       |
| Internet Gateway          | Internet access            |
| Route Table               | Traffic routing            |
| EC2                       | Web server hosting         |
| Security Groups           | Firewall rules             |
| AMI                       | Instance template image    |
| Launch Template           | EC2 launch configuration   |
| Auto Scaling Group        | Automatic scaling          |
| Application Load Balancer | Traffic distribution       |
| S3                        | Static file storage        |
| CloudWatch                | Monitoring and alarms      |
| IAM                       | Secure access management   |

---

# 🔥 Features

✅ High Availability
✅ Auto Scaling
✅ Load Balancing
✅ Secure Networking
✅ Cloud Monitoring
✅ Static File Storage
✅ Production-Style Architecture

---

# 🧠 Infrastructure Setup

## 1️⃣ VPC & Networking

* Created custom VPC using CIDR `10.0.0.0/16`
* Configured:

  * Public Subnet (`10.0.1.0/24`)
  * Private Subnet (`10.0.2.0/24`)
* Attached Internet Gateway
* Configured Route Tables

---

## 2️⃣ EC2 Web Server

* Launched Amazon Linux EC2 instance
* Installed Apache Web Server
* Hosted sample website

### Apache Installation

```bash
sudo yum update -y
sudo yum install httpd -y
sudo systemctl start httpd
sudo systemctl enable httpd
```

---

## 3️⃣ Auto Scaling

* Created AMI from configured EC2
* Configured Launch Template
* Created Auto Scaling Group:

  * Minimum: 2
  * Desired: 2
  * Maximum: 4

---

## 4️⃣ Load Balancer

* Created Application Load Balancer
* Connected Target Group with Auto Scaling Group
* Distributed traffic across multiple EC2 instances

---

## 5️⃣ S3 Bucket

* Created S3 bucket for static storage
* Configured public access for demo files

---

## 6️⃣ CloudWatch Monitoring

* Configured CloudWatch Alarm:

  * CPU Utilization > 70%
* Integrated with Auto Scaling

---

# 📸 Project Screenshots

Add screenshots here:

```text
/screenshots
```

Suggested screenshots:

* VPC
* EC2 Instances
* Auto Scaling Group
* Load Balancer
* S3 Bucket
* CloudWatch Alarm
* Working Website

---

#<img width="1536" height="1024" alt="ChatGPT Image May 6, 2026, 12_38_24 PM" src="https://github.com/user-attachments/assets/e1874603-f36e-40f4-b3ef-8ffdf7d2817f" />
 Designed and deployed a production-ready AWS architecture using EC2, Auto Scaling Groups, and Application Load Balancer to ensure scalability and high availability. Configured VPC networking, integrated S3 for static storage, and implemented CloudWatch monitoring and scaling automation.

---

# 🚀 Future Improvements

* HTTPS using ACM + Route 53
* CI/CD pipeline using Jenkins
* Docker container deployment
* Kubernetes deployment (EKS)
* Terraform Infrastructure as Code

---

# ⭐ Learning Outcome

This project helped in understanding:

* AWS networking
* Compute services
* Scaling concepts
* Monitoring & alerting
* Production infrastructure design
* Cloud security basics
