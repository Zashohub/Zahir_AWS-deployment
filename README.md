# AWS Cloud Deployment & Container Orchestration (`AWS_Zaher`)

- **Student Name:** Zaher Khan
- **AWS Account ID:** `880898519488`
- **AWS Region:** Asia Pacific (Sydney) `ap-southeast-2`
- **GitHub Repository:** `https://github.com/Zashohub/Zahir_AWS-deployment`

## Project Overview & Deployed Topologies
This repository contains the complete source code, infrastructure configurations, and documentation for deploying a decoupled full-stack application (Python Flask REST API on port `5000` + Node.js Express frontend on port `3000`) across three progressive AWS architectures:

1. **Task 1 — Single Amazon EC2 Instance (`Task1-Single-EC2-Deployment`):**
   - Deployed both the Flask backend and Express frontend concurrently on a single Ubuntu 22.04 `t3.micro` EC2 instance (`Zaher-AWS-Single-EC2-Deployment`).
2. **Task 2 — Separate Amazon EC2 Instances (`Task2-Separate-EC2-Deployment`):**
   - Decoupled the presentation and API tiers onto two separate EC2 instances (`Zaher-AWS-Backend-EC2` on port `5000` and `Zaher-AWS-Frontend-EC2` on port `3000`) communicating over HTTP.
3. **Task 3 — Docker Containers on AWS ECR, ECS Fargate & Custom VPC (`Task3-ECR-ECS-VPC`):**
   - Containerized both services, pushed images to private Amazon ECR repositories (`zaher-backend` and `zaher-frontend`), provisioned a custom VPC (`zaher-ecs-vpc` with public subnets across `ap-southeast-2a` and `ap-southeast-2b`), and deployed a multi-container ECS Fargate service (`zaher-devops-cluster` / `http://54.79.206.177:3000`).

## Cost Optimization
Following live verification and screenshot capture, all EC2 instances were terminated, the ECS service was scaled down and removed, and unused ECR/VPC resources were cleaned up to ensure **$0.00** ongoing AWS credit usage.
