# AWS Cloud Deployment & Container Orchestration (AWS_Zaher)

- **Student Name:** Zaher Khan
- **AWS Account ID:** 880898519488
- **AWS Region:** Asia Pacific (Sydney) `ap-southeast-2`
- **GitHub Repository:** https://github.com

## Deployed Architectures
1. **Task 1 (Single EC2 Instance):** Flask Backend (Port 5000) + Express Frontend (Port 3000) co-hosted on a single Ubuntu 22.04 EC2 instance (`Zaher-AWS-Single-EC2-Deployment`).
2. **Task 2 (Separate EC2 Instances):** Decoupled two-tier deployment across `Zaher-AWS-Backend-EC2` (Port 5000) and `Zaher-AWS-Frontend-EC2` (Port 3000).
3. **Task 3 (AWS ECR, ECS Fargate & Custom VPC):** Containerized Flask & Express services pushed to Amazon ECR (`zaher-backend`, `zaher-frontend`) and deployed via Amazon ECS Fargate (`zaher-devops-cluster`) inside custom VPC `zaher-ecs-vpc` (`http://54.79.206.177:3000`).

*Note: Per AWS cost-control guidelines, all EC2 instances have been stopped and the ECS service desired count scaled to 0 post-verification.*
