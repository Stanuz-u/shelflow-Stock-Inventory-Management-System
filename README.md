
# Shelflow End-to-End AWS Infrastructure, CI/CD Pipeline, monitoring and Troubleshooting

## Overview

Shelflow helps retail shops replace inaccurate manual stock-taking with a digital inventory system.

As the DevOps team, our responsibility was to take the application beyond a developer's laptop and deliver it as a secure, repeatable, production-style deployment on AWS.

## Tech Stack
Frontend Node.js, Vite, 
Nginx 
Backend .NET
Database PostgreSQL 
AWS 
Terraform
Docker
GitHub Actions


## How it will work

![System Architecture](./screenshot/solution-architecture.PNG)

- Client Request: A user initiates a request directly from their browser.
- Nginx Reverse Proxy: Intercepts incoming traffic and routes it cleanly.
- Frontend: Loads the user interface and triggers API calls.
- Nginx API Routing: Forwards API requests securely to the backend service.
- Backend: Handles business logic, validation, and authentication.
- Database: Stores and retrieves persistent inventory data in real time.

# AWS Cloud infrasture with Terraform

![System Architecture](./screenshot/Shelflow%20AWS%20Architecture%20Overview.png)

Using Terraform in the eu-north-1 region which contain the bootrap folder and infrastructure folder which includes:

### Boostrap (S3 bucket teraform_state)

- S3 bucket versioning to preserve previous state versions.
- Server-side encryption to protect stored state.
- Public access blocking to prevent public exposure.
- Bucket ownership controls.
- A separate state key for each environment.
- Native S3 state locking using use_lockfile = true, without creating a DynamoDB lock table.

### infrastructure folder
- Two Amazon ECR repositories (shelflow-frontend and shelflow-backend) outside the VPC for Docker image storage.
- A dedicated VPC (10.0.0.0/16) with a single public subnet (10.0.1.0/24) for application hosting.
- An Internet Gateway and route table for public subnet connectivity.
- An IAM Instance Profile with ECR Pull and SSM policies for secure, keyless image retrieval.
- An Ubuntu EC2 instance configured with encrypted gp3 storage to run both frontend and backend containers.

## CI/CD Pipeline

![CI/CD Pipeline](./screenshot/CICD.jpg)
### Stage 
• Source Control: Separate Frontend and Backend GitHub repos configured with Dockerfiles, github/workflows and workflow files.
• Test & Audit: Verifies code before it reaches main and audits for vulnerable npm dependencies.
• Build & Scan: Builds Frontend and Backend Docker images via GitHub Actions and scans them for vulnerabilities using Trivy.
• Registry Publish: Pushes latest, commit SHA, and version tags to AWS ECR.
• Server & Config Setup: Connects via SSH to the AWS EC2 Ubuntu instance (/opt/shelflow) and configures Main .env (DB), Nginx (routing), Backend .env (API), and Frontend .env (UI).
• Deploy: Pulls the selected image version on EC2 and runs the multi-container stack using docker-compose.yml.

## Security

- Secrets stored in GitHub Actions secrets and a restricted server `.env` (`chmod 600`)
- Database port closed to public access after connection with backend.
- `.gitignore` and `.dockerignore` prevent secret leakage
- Dependency and container image scanning in every pipeline run
- Minimal production images through multi-stage builds

# command on .github/workflow to Deploy or roll back
docker compose pull
docker compose up -d
docker compose ps
```

# What broke & How i fix it

1. During CI/CD pipeline execution, `npm audit` flagged 9 vulnerabilities across `react-router-dom` (production runtime) and `vitest`, `postcss`, and `vite` (dev/build tools).
### Actions Taken
- Identified that `react-router-dom` (`@remix-run/router`) poses a live production risk, while the remaining vulnerabilities are scoped to development and build dependencies.
- Intentionally avoided running `npm audit fix --force`, as forcing updates would cause breaking major version jumps across `react-router-dom` and `vitest`.
- Respected application ownership boundaries by opening an actionable GitHub Issue (see **Issue #2**) for the frontend team to safely upgrade and test the affected packages while keeping the security gate active.



2.  Trivy container scanning flagged 3 High-severity vulnerabilities in Alpine Linux `3.24.4` affecting `busybox`, `busybox-binsh`, and `ssl_client.
 **Action Taken:** 
  - Updated the `Dockerfile` runtime stage to run `apk update && apk upgrade --no-cache`, patching `busybox during image build.
  - Verified the rebuilt container image passed the Trivy security scan with **0 High/

**Command used:**
```
RUN apk update && apk upgrade --no-cache
```

3. Backend Container Restart Loop
• Finding: Inspected the restarting backend container using docker logs and found a PostgreSQL connection failure caused by mismatched database credentials.
• Fix: Aligned the backend and PostgreSQL credentials, verified connectivity with a PostgreSQL client using # Replace <DB_USER>, <DB_PASSWORD>, <EC2_PUBLIC_IP>, and <DB_NAME> with your actual credentials
psql 'postgresql://<DB_USER>:<DB_PASSWORD>@<EC2_PUBLIC_IP>:5432/<DB_NAME>?sslmode=disable', and confirmed the container stabilized.
Ensure port is open in the security group.

**Command used:**
```
psql 'postgresql://<DB_USER>:<DB_PASSWORD>@<EC2_PUBLIC_IP>:5432/<DB_NAME>?sslmode=disable'

docker log 
docker ps -a
```



