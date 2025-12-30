# CI/CD Pipeline on AWS using Terraform, Jenkins & Docker

## Overview
This project demonstrates a complete CI/CD pipeline that provisions cloud infrastructure using Terraform and deploys a containerized application using Jenkins.

## Architecture
- AWS EC2 for Jenkins
- Docker for application containerization
- Amazon ECR for image storage
- Terraform for Infrastructure as Code
- GitHub Webhooks for CI/CD triggers

## Workflow
1. Code pushed to GitHub
2. Jenkins pipeline triggered automatically
3. Docker image built and pushed to ECR
4. Application deployed to EC2

## Tools & Technologies
- AWS (EC2, ECR, IAM)
- Terraform
- Jenkins
- Docker
- GitHub

## What I Learned
- Designing CI/CD pipelines from scratch
- Writing production-ready Terraform
- Automating deployments
- Debugging real pipeline failures

## Future Improvements
- Add monitoring (Prometheus/Grafana)
- Add security scanning
- Blue/Green deployment
