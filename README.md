# 🚀 DevOps Task

![Terraform](https://img.shields.io/badge/Terraform-IaC-623CE4?style=for-the-badge&logo=terraform)
![AWS](https://img.shields.io/badge/AWS-Cloud-orange?style=for-the-badge&logo=amazonaws)
![Docker](https://img.shields.io/badge/Docker-Container-blue?style=for-the-badge&logo=docker)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-CI/CD-2088FF?style=for-the-badge&logo=githubactions)
![Python](https://img.shields.io/badge/Python-Flask-green?style=for-the-badge&logo=python)

---

# 📖 Project Overview

This project demonstrates a production-inspired AWS infrastructure for a startup backend platform using **Terraform**, **Docker**, **GitHub Actions**, and **Python Flask**.

The infrastructure provisions a secure AWS networking environment with a custom VPC, public and private subnets, an EC2 instance for running a Dockerized backend, IAM roles for secure AWS access, and security groups for controlled communication. The overall architecture also includes Amazon RDS (PostgreSQL), Amazon ElastiCache (Redis), and Amazon S3.

---

# 🏗 AWS Architecture

The application is deployed inside a custom Amazon VPC with public and private subnets. The Flask backend runs inside a Docker container on an EC2 instance located in the public subnet. PostgreSQL (Amazon RDS) and Redis (Amazon ElastiCache) are placed inside the private subnet for enhanced security. Amazon S3 is used for object storage, and an IAM Role provides secure access to AWS resources without storing credentials on the server.

<p align="center">
  <img src="architecture/architecture.png" alt="AWS Architecture" width="1000">
</p>

---

# 📁 Project Structure

```text
devops-task
│
├── .github/
│   └── workflows/
│       └── ci.yml
│
├── app/
│   ├── app.py
│   ├── Dockerfile
│   ├── requirements.txt
│   └── .dockerignore
│
├── architecture/
│   └── architecture.png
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
├── README.md
├── LICENSE
└── .gitignore
```

---

# ☁ AWS Services Used

- Amazon VPC
- Public Subnet
- Private Subnet
- Internet Gateway
- Amazon EC2
- IAM Role
- IAM Instance Profile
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

### Initialize Terraform

```bash
terraform init
```

### Validate

```bash
terraform validate
```

### Plan

```bash
terraform plan
```

### Apply

```bash
terraform apply
```

---

# 🐳 Docker

### Build Docker Image

```bash
cd app
docker build -t startup-backend .
```

### Run Container

```bash
docker run -d -p 5000:5000 startup-backend
```

### Application

```
http://localhost:5000
```

### Health Check

```
http://localhost:5000/health
```

---

# 🔄 CI/CD Pipeline

GitHub Actions automatically performs the following tasks:

- Checkout Repository
- Setup Python
- Install Dependencies
- Validate Flask Application
- Build Docker Image

### Pipeline Trigger

- Push to `main`
- Pull Request to `main`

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

- Replace EC2 with Amazon ECS or Amazon EKS
- Store container images in Amazon ECR
- Add an Application Load Balancer
- Enable Auto Scaling
- Deploy Multi-AZ Amazon RDS
- Use Redis Cluster Mode
- Organize infrastructure using Terraform Modules
- Extend GitHub Actions for automatic deployment
- Add CloudWatch monitoring and logging

---

# 🚀 Future Improvements

- HTTPS using AWS ACM
- Route 53 DNS
- AWS CloudWatch
- Prometheus & Grafana
- Terraform Modules
- AWS Secrets Manager
- Blue-Green Deployment
- Infrastructure Monitoring

---

# 👨‍💻 Author

**Tharun Kumaran**

DevOps Engineer | AWS | Terraform | Docker | GitHub Actions | Python