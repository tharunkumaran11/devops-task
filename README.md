# 🚀 Startup DevOps Platform

![Terraform](https://img.shields.io/badge/Terraform-IaC-623CE4?style=for-the-badge&logo=terraform)
![AWS](https://img.shields.io/badge/AWS-Cloud-orange?style=for-the-badge&logo=amazonaws)
![Docker](https://img.shields.io/badge/Docker-Container-blue?style=for-the-badge&logo=docker)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-CI/CD-2088FF?style=for-the-badge&logo=githubactions)
![Python](https://img.shields.io/badge/Python-Flask-green?style=for-the-badge&logo=python)

## 📖 Project Overview

This project demonstrates a production-inspired AWS infrastructure for a startup backend platform using Infrastructure as Code (Terraform), Docker, GitHub Actions, and Python Flask.

The infrastructure provisions a secure AWS networking environment with a VPC, public and private subnets, an EC2 instance for running a Dockerized backend, IAM roles for secure AWS access, and security groups for controlled communication. The architecture also includes Amazon RDS (PostgreSQL), Amazon ElastiCache (Redis), and Amazon S3 as part of the overall system design.

---

# 🏗 AWS Architecture

> Save your architecture diagram inside the **architecture/** folder as **architecture.png**.

```text
Users
   │
Internet
   │
Internet Gateway
   │
VPC
├── Public Subnet
│     └── EC2 (Docker + Flask)
│
└── Private Subnet
      ├── Amazon RDS (PostgreSQL)
      └── Amazon ElastiCache (Redis)

EC2
├── IAM Role
└── Amazon S3
```

---

# 📁 Project Structure

```text
startup-devops-platform
│
├── architecture/
│
├── terraform/
│   ├── provider.tf
│   ├── variables.tf
│   ├── main.tf
│   ├── vpc.tf
│   ├── subnet.tf
│   ├── security.tf
│   ├── iam.tf
│   ├── ec2.tf
│   └── outputs.tf
│
├── app/
│   ├── app.py
│   ├── Dockerfile
│   └── requirements.txt
│
├── .github/
│   └── workflows/
│       └── ci.yml
│
├── README.md
├── LICENSE
└── .gitignore
```

---

# ☁ AWS Services Used

- Amazon VPC
- Public & Private Subnets
- Internet Gateway
- Amazon EC2
- IAM Role & Instance Profile
- Security Groups
- Amazon S3
- Amazon RDS (Architecture)
- Amazon ElastiCache Redis (Architecture)

---

# ⚙ Infrastructure as Code

Terraform provisions:

- Custom VPC
- Public Subnet
- Private Subnet
- Internet Gateway
- Route Table
- Security Groups
- IAM Role
- IAM Instance Profile
- EC2 Instance

Initialize Terraform

```bash
terraform init
```

Validate

```bash
terraform validate
```

Plan

```bash
terraform plan
```

Apply

```bash
terraform apply
```

---

# 🐳 Docker

Build the image

```bash
cd app

docker build -t startup-backend .
```

Run the container

```bash
docker run -d -p 5000:5000 startup-backend
```

Application

```
http://localhost:5000
```

Health Check

```
http://localhost:5000/health
```

---

# 🔄 CI/CD Pipeline

GitHub Actions automatically performs the following:

- Checkout Repository
- Setup Python
- Install Dependencies
- Validate Flask Application
- Build Docker Image

Pipeline Trigger

- Push to main
- Pull Request to main

---

# 🔒 Security

- IAM Role attached to EC2
- No AWS Access Keys stored on EC2
- Security Groups restrict inbound traffic
- PostgreSQL accessible only from EC2
- Redis accessible only from EC2

---

# 📈 Scaling Strategy

To support multiple backend services in a production environment, this architecture can be enhanced by:

- Replacing EC2 with Amazon ECS or Amazon EKS
- Storing container images in Amazon ECR
- Adding an Application Load Balancer
- Enabling Auto Scaling
- Deploying Multi-AZ Amazon RDS
- Using Redis Cluster Mode
- Managing Terraform with reusable modules
- Extending GitHub Actions to deploy automatically

---

# 🚀 Future Improvements

- HTTPS using AWS ACM
- Route 53 DNS
- CloudWatch Monitoring
- Prometheus & Grafana
- Terraform Modules
- AWS Secrets Manager
- Blue/Green Deployments

---

# 👨‍💻 Author

**Tharun Kumaran M**

DevOps Engineer | AWS | Terraform | Docker | GitHub Actions | Python