
# End-to-End AWS Infrastructure, CI/CD, Monitoring & Troubleshooting


## Overview

Shelflow helps retail shops replace inaccurate manual stock-taking with a digital inventory system.

As the DevOps team, our responsibility was to take the application beyond a developer's laptop and deliver it as a secure, repeatable, production-style deployment on AWS.

## Repositories

This project is made up of three repositories:


## Tech Stack
- Frontend Node.js, Vite, 
- Nginx 
- Backend .NET
- Database PostgreSQL 
- AWS 
- Terraform
- Docker
- GitHub Actions

## How It Works

![Solution Architecture](./screenshot/solution-architecture.PNG)

1. **Client request:** the user opens Shelflow in their browser
2. **Nginx reverse proxy:** receives and routes all incoming traffic
3. **Frontend:** loads the user interface and triggers API calls
4. **Nginx API routing:** forwards API requests to the backend service
5. **Backend:** handles business logic, validation, and authentication
6. **Database:** stores and retrieves persistent inventory data

# Frontend and backend file structure

```text
shelflow-frontend/
├── README.md
├── Dockerfile
├── nginx.conf
├── docker-entrypoint.sh
├── .github/workflows/frontend-ci.yml
├── package.json
└── src/

shelflow-backend/
├── README.md
├── Dockerfile
├── .github/workflows/backend-ci.yml
├── Shelflow.Api.csproj
├── Program.cs
└── Controllers/
```

## AWS Infrastructure with Terraform

![AWS Architecture](./screenshot/Shelflow%20AWS%20Architecture%20Overview.png)

Infrastructure is provisioned in `eu-north-1` and split into two folders: `bootstrap/` and `infrastructure/`.

**File structure terraform**

```text
terraform/
│
├── README.md
│
├── bootstrap/
│   ├── main.tf            ← S3 state bucket
│   ├── variables.tf
│   ├── outputs.tf
│   └── terraform.tf
│
└── infrastructure/
    ├── backend.tf         ← points to S3 state
    ├── providers.tf
    ├── main.tf            ← calls all modules
    ├── variables.tf
    ├── outputs.tf
    ├── terraform.tfvars.example
    │
    └── modules/
        ├── vpc/
        │   ├── main.tf        ← VPC, subnet, IGW, route table
        │   ├── variables.tf
        │   └── outputs.tf
        ├── ecr/
        │   ├── main.tf        ← frontend + backend repos
        │   ├── variables.tf
        │   └── outputs.tf
        ├── iam/
        │   ├── main.tf        ← role, policies, instance profile
        │   ├── variables.tf
        │   └── outputs.tf
        ├── ec2/
        │   ├── main.tf        ← instance, security group, gp3 volume
        │   ├── variables.tf
        │   └── outputs.tf
        └── route53/
            ├── main.tf        ← hosted zone + A record
            ├── variables.tf
            └── outputs.tf
```text
### Bootstrap: Remote State

- S3 bucket for Terraform state with versioning enabled
- Server-side encryption for stored state
- Public access blocked and bucket ownership controls enforced
- Separate state key per environment
- Native S3 state locking with `use_lockfile = true`, no DynamoDB table required

### Infrastructure

- Two ECR repositories, `shelflow-frontend` and `shelflow-backend`, for image storage
- Dedicated VPC `10.0.0.0/16` with public subnet `10.0.1.0/24`
- Internet Gateway and route table for public connectivity
- IAM Instance Profile with ECR pull and SSM policies for secure, keyless image retrieval
- Ubuntu EC2 instance with encrypted gp3 storage running the container stack

## CI/CD Pipeline

![CI/CD Pipeline](./screenshot/CICD.jpg)

- Source Control: Separate Frontend and Backend GitHub repos configured with Dockerfiles, github/workflows and workflow files.
- Test & Audit: Verifies code before it reaches main and audits for vulnerable npm dependencies.
- Build & Scan: Builds Frontend and Backend Docker images via GitHub Actions and scans them for vulnerabilities using Trivy.
- Registry Publish: Pushes latest, commit SHA, and version tags to AWS ECR.
- Server & Config Setup: Connects via SSH to the AWS EC2 Ubuntu instance (/opt/shelflow) and configures Main .env (DB), Nginx (routing), Backend .env (API), and Frontend .env (UI).
- Deploy: Pulls the selected image version on EC2 and runs the multi-container stack using docker-compose.yml.


### Deploy or Roll Back

```bash
docker compose pull
docker compose up -d
docker compose ps
```

## Security

- Secrets in GitHub Actions secrets and a restricted server `.env` (`chmod 600`)
- Database port closed to public access after backend connectivity is verified
- `.gitignore` and `.dockerignore` prevent secret leakage
- Dependency and container scanning on every pipeline run
- Minimal production images through multi-stage builds
- Keyless ECR access through an IAM Instance Profile

## What Broke & How I Fixed It

### 1. npm audit flagged 9 vulnerabilities

`react-router-dom` carried a live production risk through `@remix-run/router`, while `vitest`, `postcss`, and `vite` issues were scoped to dev/build tooling.

I deliberately avoided `npm audit fix --force`, since forced upgrades would cause breaking major-version jumps. Instead, I opened **Issue #2** for the frontend team to upgrade and test safely, keeping the security gate active.

### 2. Trivy flagged 3 High-severity image vulnerabilities

Alpine Linux `3.24.4` packages `busybox`, `busybox-binsh`, and `ssl_client` were affected. I patched the runtime stage during image build:

```dockerfile
RUN apk update && apk upgrade --no-cache
```

The rebuilt image passed Trivy with **0 High-severity findings**.

### 3. Backend container restart loop

`docker logs` showed a PostgreSQL connection failure from mismatched database credentials. I aligned the backend and database credentials, verified connectivity with a PostgreSQL client, and confirmed the container stabilised:

```bash
docker ps -a
docker logs <backend-container>
psql 'postgresql://<DB_USER>:<DB_PASSWORD>@<EC2_PUBLIC_IP>:5432/<DB_NAME>?sslmode=disable'
```
The database port was opened in the security group only for verification, then closed to public access.

## Author

**Stanley Uzowuru** · DevOps Engineer

[LinkedIn](ADD_URL) · [GitHub](ADD_URL)