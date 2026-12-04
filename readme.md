```markdown
<div align="center">

# TeamHub
**A centralized workspace for modern teams to collaborate, manage projects, and streamline workflows.**

[![Backend](https://img.shields.io/badge/Repo-Backend-blue?logo=github)](https://github.com/Priyanshu-310704/teamhub-backend)
[![Frontend](https://img.shields.io/badge/Repo-Frontend-61DAFB?logo=github)](https://github.com/Priyanshu-310704/teamhub-frontend)
[![Infrastructure](https://img.shields.io/badge/Repo-Infrastructure-7B42BC?logo=github)](https://github.com/Priyanshu-310704/teamhub-infrastructure)

![Java](https://img.shields.io/badge/Java-25-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.x-6DB33F?logo=springboot&logoColor=white)
![React](https://img.shields.io/badge/React-TypeScript-20232A?logo=react&logoColor=61DAFB)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Flyway-316192?logo=postgresql&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-AWS-7B42BC?logo=terraform&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Jenkins-2496ED?logo=docker&logoColor=white)

</div>

---

## Overview

**TeamHub** is a full-stack team collaboration and project management platform built to simplify how engineering organizations organize projects, coordinate teams, and track delivery workflows. 

The platform follows a decoupled, multi-repository architecture separating client interfaces, core business APIs, and cloud infrastructure automation.

### Ecosystem Repositories

| Component | Repository | Primary Responsibility |
| :--- | :--- | :--- |
| **Frontend** | [`teamhub-frontend`](https://github.com/Priyanshu-310704/teamhub-frontend) | Responsive React + TypeScript client interface and state management |
| **Backend** | [`teamhub-backend`](https://github.com/Priyanshu-310704/teamhub-backend) | RESTful APIs, RBAC security, business logic, persistence, and AI services |
| **Infrastructure** | [`teamhub-infrastructure`](https://github.com/Priyanshu-310704/teamhub-infrastructure) | Terraform IaC, CI/CD pipelines, deployment/rollback scripts, and monitoring |

---

## Key Features

- **Project & Task Management:** Create projects, assign tasks to team members, set priority levels, and track progress across workflow stages.
- **Team Collaboration:** Centralized workspaces for coordinating deliverables and sharing status updates.
- **Role-Based Access Control (RBAC):** Granular endpoint and resource protection powered by Spring Security and JWT authentication.
- **AI-Assisted Workflows:** Integrated Spring AI and Google GenAI capabilities to assist with project and task operations.
- **Automated Infrastructure & Rollbacks:** Repeatable AWS provisioning via Terraform paired with health-checked deployment and automated rollback scripts.
- **Full-Stack Observability:** Real-time application metrics and system health dashboards powered by Prometheus and Grafana.

---

## System Architecture

```text
                        ┌─────────────┐
                        │    Users    │
                        └──────┬──────┘
                               │ HTTPS
                               ▼
                 ┌───────────────────────────┐
                 │  React + TypeScript SPA   │
                 └─────────────┬─────────────┘
                               │ REST APIs (JWT)
                               ▼
          ┌─────────────────────────────────────────┐
          │         Spring Boot 4.x Backend         │
          │  ┌───────────┐ ┌──────────┐ ┌─────────┐ │
          │  │ Security  │ │ Services │ │Spring AI│ │
          │  └─────┬─────┘ └────┬─────┘ └────┬────┘ │
          └────────┼────────────┼────────────┼──────┘
                   └────────────┼────────────┘
                                │ JPA / HikariCP
                                ▼
                   ┌─────────────────────────┐
                   │  PostgreSQL + Flyway    │
                   └─────────────────────────┘

─────────────────────────────────────────────────────────────
                   Infrastructure & DevOps
  [Terraform] ──► [AWS] ◄── [Jenkins CI/CD] ◄── [Docker]
                    │
                    └──► [Prometheus & Grafana]

```

---

## Technology Stack

| Layer | Technologies |
| --- | --- |
| **Frontend** | React, TypeScript, Component-Based Architecture |
| **Backend** | Java 25, Spring Boot 4.x, Spring Security, Spring Data JPA / Hibernate, JWT |
| **Database** | PostgreSQL, Flyway Migrations, HikariCP |
| **AI Integration** | Spring AI, Google GenAI |
| **DevOps & Cloud** | AWS, Terraform, Docker, Docker Compose, Jenkins |
| **Observability** | Prometheus, Grafana |

---

## Repository Structure (`teamhub-infrastructure`)

```text
teamhub-infrastructure/
├── terraform/                     # AWS Infrastructure as Code (IaC) definitions
├── scripts/                       # Automated deployment, health-check & rollback scripts
├── TeamHubFinalProjectReport1.pdf # Comprehensive project & architecture report
├── .gitignore
└── README.md

```

---

## Infrastructure & Deployment Workflow

* **Infrastructure as Code (Terraform):** Defines and provisions cloud compute, networking, and database resources reproducibly.
* **Containerization (Docker):** Ensures parity across local development, CI testing, and production environments.
* **CI/CD Pipelines (Jenkins):** Automates build verification, container packaging, and deployment triggers.
* **Resilient Deployments:** Custom shell automation verifies post-deploy health endpoints and automatically triggers rollbacks if checks fail.
* **Monitoring (Prometheus & Grafana):** Scrapes JVM/application metrics and visualizes system performance.

---

## Getting Started

### Prerequisites

* [Git](https://git-scm.com/)
* [Terraform](https://developer.hashicorp.com/terraform/downloads) (`>= 1.5`)
* [Docker & Docker Compose](https://docs.docker.com/get-docker/)
* Configured AWS CLI credentials (`aws configure`)

### 1. Clone Repositories

```bash
# Clone the infrastructure repository
git clone [https://github.com/Priyanshu-310704/teamhub-infrastructure.git](https://github.com/Priyanshu-310704/teamhub-infrastructure.git)
cd teamhub-infrastructure

# Optional: Clone application repositories alongside infrastructure
git clone [https://github.com/Priyanshu-310704/teamhub-backend.git](https://github.com/Priyanshu-310704/teamhub-backend.git)
git clone [https://github.com/Priyanshu-310704/teamhub-frontend.git](https://github.com/Priyanshu-310704/teamhub-frontend.git)

```

### 2. Provision Infrastructure

```bash
cd terraform

# Initialize providers and modules
terraform init

# Preview infrastructure changes
terraform plan

# Apply configuration (ensure AWS credentials and tfvars are configured)
terraform apply

```

> **Note:** Configure your environment-specific variables (`terraform.tfvars`) and verify AWS IAM permissions before running `terraform apply`.

---

## Documentation

For detailed system design, database schemas, API specifications, and implementation notes, refer to [`TeamHubFinalProjectReport1.pdf`](https://www.google.com/search?q=./TeamHubFinalProjectReport1.pdf) in this repository.

---

## Author

**Priyanshu**

Full-Stack & DevOps Engineer — Java • Spring Boot • React • Cloud Infrastructure

---
