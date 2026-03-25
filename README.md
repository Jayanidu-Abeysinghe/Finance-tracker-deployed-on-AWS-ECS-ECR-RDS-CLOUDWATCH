# Finance-tracker-deployed-on-AWS-ECS-ECR-RDS-CLOUDWATCH
Full-stack personal finance app built with Node.js + MySQL, containerized with Docker, pushed to ECR, orchestrated on ECS (Fargate), backed by RDS, and monitored with CloudWatch logging, metrics, and alerts.

A full‑stack finance tracking application deployed on AWS using Docker, ECS (Fargate), and RDS MySQL.
The app allows users to add and view expenses, with all data stored in a managed database, and includes monitoring, logging, and self‑healing capabilities.

<p align="center">
  <img src="https://github.com/Jayanidu-Abeysinghe/Finance-tracker-deployed-on-AWS-ECS-ECR-RDS-CLOUDWATCH/blob/main/images/diagram.png" width="700"><br><br>
  <em>Architecture Diagram</em>
</p>

<p align="center">
  <img src="https://github.com/Jayanidu-Abeysinghe/Finance-tracker-deployed-on-AWS-ECS-ECR-RDS-CLOUDWATCH/blob/main/images/1.png" width="700"><br><br>
  <em>Finance Tracker UI running on ECS with public IP</em>
</p>

## Project Overview
- Frontend: HTML, CSS, JavaScript (static files served by Express)
- Backend: Node.js / Express REST API
- Database: MySQL (Amazon RDS)
- Containerization: Docker, image stored in Amazon ECR
- Orchestration: AWS ECS (Fargate) – serverless containers
- Logging & Monitoring: CloudWatch logs, CPU alarm, error metric filter with SNS email alerts
- Self‑healing: ECS automatically restarts failed tasks

  ### The application was built from scratch and deployed entirely on AWS free tier.


## 🛠️ Tech Stack

| Category          | Technology                  |
|-------------------|-----------------------------|
| Frontend          | HTML5, CSS3, JavaScript     |
| Backend           | Node.js, Express            |
| Database          | MySQL (Amazon RDS)          |
| Container         | Docker, Amazon ECR          |
| Orchestration     | Amazon ECS (Fargate)        |
| Monitoring        | Amazon CloudWatch           |
| Version Control   | Git & GitHub                |

### Key AWS Services in Action
- **Amazon ECR** → Stores and manages Docker images securely
- **Amazon ECS (Fargate)** → Serverless container orchestration - no EC2 management needed
- **Amazon RDS (MySQL)** → Managed relational database with automated backups & scaling
- **Amazon CloudWatch** → Metrics, logs, dashboards, and alarms for observability

## 📋 Prerequisites

- **AWS Account** (Free Tier works fine)
- **AWS CLI** installed & configured  
  `aws configure`
- **Docker Desktop**
- **Node.js + npm** (for local development/testing)
- **MySQL client** (MySQL Workbench, DBeaver, etc.)

## 🏗️ Step-by-Step Deployment Guide

### 1. Local Development & Database Setup

I built the Node.js application with a MySQL backend.  
Local MySQL (XAMPP) was used for development, with a table `expenses` created via `init.sql`.

```sql
-- db/init/init.sql
CREATE TABLE IF NOT EXISTS expenses (
  id INT AUTO_INCREMENT PRIMARY KEY,
  description VARCHAR(255) NOT NULL,
  amount DECIMAL(10,2) NOT NULL,
  category VARCHAR(50) NOT NULL,
  date DATETIME DEFAULT CURRENT_TIMESTAMP
);
```
The app runs on port 3000. After testing locally, I containerized it.

### 2. Dockerization

I created a production-optimized **Dockerfile** using a multi-stage build approach with `node:20-alpine` for a small, secure, and fast image.  
A `docker-compose.yml` file is also included for easy local development and testing.

| ![Finance Tracker UI 1](https://github.com/Jayanidu-Abeysinghe/Finance-tracker-deployed-on-AWS-ECS-ECR-RDS-CLOUDWATCH/blob/main/images/3.png) | ![Finance Tracker UI 2](https://github.com/Jayanidu-Abeysinghe/Finance-tracker-deployed-on-AWS-ECS-ECR-RDS-CLOUDWATCH/blob/main/images/2.png) |
| :--: | :--: |
| <em>Dockerfile</em> | <em>docker-compose.yml</em> |


### Build the image locally

```bash
docker build -t finance-tracker .
```

### Test with Docker Compose
```bash
docker-compose up
```

<p align="center">
  <img src="https://github.com/Jayanidu-Abeysinghe/Finance-tracker-deployed-on-AWS-ECS-ECR-RDS-CLOUDWATCH/blob/main/images/14.png" width="700"><br><br>
  <em>Build the image locally</em>
</p>

The app was accessible at http://localhost:3000.

### 3. Pushing Image to Amazon ECR

- Created an ECR repository `finance-tracker`
- Logged in to Docker with the ECR credentials
- Tagged the image and pushed it

```bash
aws ecr get-login-password --region ap-south-1 | docker login --username AWS --password-stdin 684707795046.dkr.ecr.ap-south-1.amazonaws.com

docker tag finance-tracker:latest 684707795046.dkr.ecr.ap-south-1.amazonaws.com/finance-tracker:latest

docker push 684707795046.dkr.ecr.ap-south-1.amazonaws.com/finance-tracker:latest
```

<p align="center">
  <img src="https://github.com/Jayanidu-Abeysinghe/Finance-tracker-deployed-on-AWS-ECS-ECR-RDS-CLOUDWATCH/blob/main/images/4.png" width="700"><br><br>
  <em>Pushing image using AWS CLI</em>
</p>

<p align="center">
  <img src="https://github.com/Jayanidu-Abeysinghe/Finance-tracker-deployed-on-AWS-ECS-ECR-RDS-CLOUDWATCH/blob/main/images/5.png" width="700"><br><br>
  <em>Image successfully pushed to ECR</em>
</p>


### 4. Amazon RDS (MySQL) Setup

- Created a MySQL instance (db.t3.micro, 20 GiB storage, free tier)

- Security Group Configuration (critical step):
  - In the RDS console, noted the VPC security group attached to the instance (e.g., sg-0b7b95a3926e2393d).
  - Found the security group used by the ECS task (e.g., sg-038f943a6ae489ec7).
  - Added an inbound rule to the RDS security group allowing MySQL/Aurora (port 3306) with source = the ECS security group.
  - This ensures only the ECS tasks can connect to the database, keeping RDS private.

- Enabled Public Access temporarily to run the table creation script (then disabled it).

- Created database `finance_tracker_db` and table `expenses` via MySQL Workbench.

<p align="center">
  <img src="https://github.com/Jayanidu-Abeysinghe/Finance-tracker-deployed-on-AWS-ECS-ECR-RDS-CLOUDWATCH/blob/main/images/9.png" width="700"><br><br>
  <em>Running the SQL script via MySQL Workbench</em>
</p>

<p align="center">
  <img src="https://github.com/Jayanidu-Abeysinghe/Finance-tracker-deployed-on-AWS-ECS-ECR-RDS-CLOUDWATCH/blob/main/images/7.png" width="700"><br><br>
  <em>RDS Database</em>
</p>

<p align="center">
  <img src="https://github.com/Jayanidu-Abeysinghe/Finance-tracker-deployed-on-AWS-ECS-ECR-RDS-CLOUDWATCH/blob/main/images/13.png" width="700"><br><br>
  <em>Inbound rule allowing MySQL traffic only from the ECS security group</em>
</p>

## 5. ECS Task Definition & Service

- Task Definition (Fargate):
  - Image: ECR image URI
  - Port mapping: 3000
  - Environment variables (from RDS):
    - DB_HOST = RDS endpoint
    - DB_USER = root
    - DB_PASSWORD = (secret)
    - DB_NAME = finance_tracker_db
  - Logging: awslogs driver with log group `/ecs/finance-taskdf`

<p align="center">
  <img src="https://github.com/Jayanidu-Abeysinghe/Finance-tracker-deployed-on-AWS-ECS-ECR-RDS-CLOUDWATCH/blob/main/images/10.png" width="700"><br><br>
  <em>Task definition with environment variables</em>
</p>

### Service

- Cluster: finance-cluster
- Desired tasks: 1
- Networking: default VPC, public IP enabled, security group allowing inbound TCP/3000 from 0.0.0.0/0 (for testing; later restrict to your IP)
- Public IP enabled – the task gets a public IPv4 address

<p align="center">
  <img src="https://github.com/Jayanidu-Abeysinghe/Finance-tracker-deployed-on-AWS-ECS-ECR-RDS-CLOUDWATCH/blob/main/images/11.png" width="700"><br><br>
  <em>ECS service with one running task</em>
</p>


## 6. Monitoring & Alarms

- CloudWatch Logs
  - Enabled the awslogs driver in the task definition.
  - Logs appear in CloudWatch under the log group `/ecs/finance-taskdf`.

<p align="center">
  <img src="https://github.com/Jayanidu-Abeysinghe/Finance-tracker-deployed-on-AWS-ECS-ECR-RDS-CLOUDWATCH/blob/main/images/12.png" width="700"><br><br>
  <em>Application logs in CloudWatch</em>
</p>

## ✅ Conclusion

This project demonstrates the end‑to‑end process of containerising a Node.js application and deploying it on AWS using modern cloud‑native services. It includes:

- Local development with Docker
- Image management via Amazon ECR
- Serverless container orchestration with ECS Fargate
- Managed database (RDS) with secure security group configuration
- Centralised logging with CloudWatch
- Proactive monitoring and alerting
- Resilience testing

The application is live, scalable, and production‑ready.

## 📸 Screenshots

All screenshots used in this README can be found in the `/images` folder.  
They illustrate each phase of the deployment.


## Acknowledgements

- AWS for providing the free tier
- Node.js and Express communities
- Docker documentation

## 📬 Contact

For questions or suggestions, please open an issue or reach out via LinkedIn.

