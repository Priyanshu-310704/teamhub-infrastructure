# TeamHub – Team Collaboration & Project Management Platform

\<p align="center">   \<strong>A centralized workspace for modern teams to collaborate, manage projects, and streamline workflows.\</strong> \</p>

\<p align="center">   \<a href="[https://github.com/Priyanshu-310704/teamhub-backend](https://github.com/Priyanshu-310704/teamhub-backend)">Backend\</a> •   \<a href="[https://github.com/Priyanshu-310704/teamhub-frontend](https://github.com/Priyanshu-310704/teamhub-frontend)">Frontend\</a> •   \<a href="[https://github.com/Priyanshu-310704/teamhub-infrastructure](https://github.com/Priyanshu-310704/teamhub-infrastructure)">Infrastructure\</a> \</p>

---

## Overview

**TeamHub** is a full-stack team collaboration and project management platform designed to simplify how organizations manage projects, coordinate teams, and track development workflows.

It provides a centralized workspace where teams can organize projects, manage tasks, assign responsibilities, collaborate, and monitor progress.

The platform follows a modular architecture with independently maintained frontend, backend, and infrastructure repositories.

## Repositories

| Component      | Repository                                                                           | Description                                           |
| -------------- | ------------------------------------------------------------------------------------ | ----------------------------------------------------- |
| Frontend       | [teamhub-frontend](https://github.com/Priyanshu-310704/teamhub-frontend)             | User interface and client-side application            |
| Backend        | [teamhub-backend](https://github.com/Priyanshu-310704/teamhub-backend)               | REST APIs, business logic, security and persistence   |
| Infrastructure | [teamhub-infrastructure](https://github.com/Priyanshu-310704/teamhub-infrastructure) | Infrastructure provisioning and deployment automation |

## Key Features

- **Project Management:** Create, organize, and manage projects.
- **Task Management:** Create tasks, assign team members, set priorities, and track progress.
- **Team Collaboration:** Enable teams to coordinate work and share updates.
- **Role-Based Access Control:** Manage access based on user roles and permissions.
- **Dashboard:** Monitor project activities and task progress.
- **AI Integration:** Introduce AI-powered assistance into project workflows.
- **Infrastructure Automation:** Provision and manage infrastructure using Terraform.
- **Deployment Automation:** Automate deployment workflows with scripts and health verification.

## Technology Stack

### Frontend

- React
- TypeScript
- Modern component-based architecture

### Backend

- Java 25
- Spring Boot 4.x
- Spring Security
- Spring Data JPA / Hibernate
- REST APIs
- JWT Authentication

### Database

- PostgreSQL
- Flyway
- HikariCP

### AI Integration

- Spring AI
- Google GenAI

### DevOps & Infrastructure

- Docker
- Docker Compose
- AWS
- Terraform
- Jenkins
- Prometheus
- Grafana

## System Architecture

```text
                   USERS
                     |
                     v
              REACT FRONTEND
                     |
                REST APIs
                     |
                     v
             SPRING BOOT BACKEND
                     |
          +----------+----------+
          |          |          |
          v          v          v
       SECURITY   SERVICES   SPRING AI
          |          |          |
          +----------+----------+
                     |
                     v
                POSTGRESQL


          INFRASTRUCTURE LAYER
                     |
          +----------+----------+
          |          |          |
          v          v          v
       TERRAFORM   DOCKER    JENKINS
          |          |          |
          +----------+----------+
                     |
                     v
               AWS DEPLOYMENT
```

## Infrastructure Repository Structure

```text
teamhub-infrastructure/
│
├── terraform/
│   └── Infrastructure provisioning
│
├── scripts/
│   └── Deployment and rollback automation
│
├── TeamHubFinalProjectReport1.pdf
│
├── .gitignore
│
└── README.md
```

## Infrastructure & Deployment

The infrastructure repository contains the Terraform configurations and automation scripts used to manage TeamHub's infrastructure and deployment workflows.

### Terraform

Infrastructure as Code (IaC) is used to define and provision cloud infrastructure in a repeatable and maintainable manner.

### Deployment Automation

The deployment scripts are designed to support:

- Application deployment.
- Deployment health verification.
- Failure detection.
- Rollback to a previous deployment when required.

### Containerization

Docker provides consistent application environments across development and deployment.

### CI/CD

Jenkins is used in the project's CI/CD workflow to automate build, testing, and deployment stages.

### Monitoring

Prometheus and Grafana are part of the project's monitoring stack for collecting application metrics and visualizing system health.

## Getting Started

### 1. Clone the Infrastructure Repository

```bash
git clone https://github.com/Priyanshu-310704/teamhub-infrastructure.git

cd teamhub-infrastructure
```

### 2. Clone the Application Repositories

```bash
git clone https://github.com/Priyanshu-310704/teamhub-backend.git

git clone https://github.com/Priyanshu-310704/teamhub-frontend.git
```

### 3. Infrastructure Setup

Navigate to the Terraform directory:

```bash
cd terraform
```

Initialize Terraform:

```bash
terraform init
```

Review the infrastructure execution plan:

```bash
terraform plan
```

Apply infrastructure changes only after reviewing the plan and configuring the required AWS credentials:

```bash
terraform apply
```

> Note: Configure the required variables, AWS credentials, and environment-specific settings before provisioning resources.

## Project Goals

- Build a maintainable full-stack application.
- Apply clean backend architecture and secure API design.
- Develop a scalable relational database model.
- Automate infrastructure provisioning.
- Establish reliable deployment and rollback workflows.
- Improve application observability through monitoring.

## Documentation

For detailed implementation and project documentation, refer to the project report included in this repository.

## Author

**Priyanshu**

Full-Stack Developer | Java | Spring Boot | React | DevOps

GitHub: [Priyanshu-310704](https://github.com/Priyanshu-310704)

---

\<p align="center">
&#x20; \<strong>TeamHub – Build Together. Work Smarter. Ship Faster.\</strong>
\</p>
