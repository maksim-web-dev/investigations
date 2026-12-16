# Investigations

A collection of my hands-on technical explorations, experiments and personal projects as a software developer.

I use this repository as a central index of what I study, build and validate across software engineering, DevOps and AI engineering. My goal is to deepen my understanding of new technologies and engineering practices through practical implementation, testing, and documented findings.

## Areas of Interest

- **Software Engineering** — backend and frontend development, system design, APIs and databases.
- **DevOps & Cloud** — containers, CI/CD, Kubernetes, cloud infrastructure and observability.
- **AI Engineering** — AI-assisted software development, specification-driven development (SDD), prompt and context engineering, agents, skills and MCP.
- **Quality & Performance** — automated testing, visual regression, load testing and reliability.

## Projects

### [PCShop](https://github.com/maksim-web-dev/pcshop)

A full-stack computer hardware e-commerce project exploring an AI-assisted software development lifecycle with Claude Code — from specifications and UI design to implementation, automated testing and human review.

**Stack:** React, TypeScript, Node.js, Fastify, Prisma, PostgreSQL, Docker Compose, Prometheus, Grafana and Playwright.

**Learning focus:** Specification-driven development, prompt and context engineering, custom AI skills, subagents, MCP integration and structured quality assurance with human approval gates.

| Professional | Premium | Gaming |
| :---: | :---: | :---: |
| ![Professional theme](docs/screenshots/pcshop/professional-home-1440.png) | ![Premium theme](docs/screenshots/pcshop/premium-home-1440.png) | ![Gaming theme](docs/screenshots/pcshop/gaming-home-1440.png) |

Three visual themes share a single codebase and the same business logic.

[Source code](https://github.com/maksim-web-dev/pcshop) · [AI Engineering workflow](https://github.com/maksim-web-dev/pcshop/blob/HEAD/AI-ENGINEERING.md) · [Architecture](https://github.com/maksim-web-dev/pcshop/blob/HEAD/ARCHITECTURE.md) · [Testing](https://github.com/maksim-web-dev/pcshop/blob/HEAD/TESTING.md)

### [English-way — Spring Boot Backend & AWS Deployment](https://github.com/maksim-web-dev/EnglishWayPlatform_SpringRest)

An English-learning web application with a Java/Spring Boot REST API and a separate Angular frontend, deployed to AWS. The project explores containerized application deployment, cloud networking and automated delivery.

**Stack:** Java 17, Spring Boot, Spring Security, JWT, PostgreSQL, Flyway, Gradle, Docker, Angular, AWS ECS Fargate, ECR, RDS, S3, CloudFront, ALB, VPC, Secrets Manager, CloudWatch and GitHub Actions.

**Learning focus:** Designing AWS infrastructure across two Availability Zones, running ECS and RDS in private subnets, using VPC endpoints instead of a NAT gateway, managing secrets and IAM permissions, configuring health checks and implementing CI/CD with GitHub Actions and OIDC.

![English-way AWS architecture](docs/screenshots/english-way/aws-architecture.png)

<details>
<summary>AWS network architecture and application screenshot</summary>

**VPC resource map**

![English-way AWS VPC resource map](docs/screenshots/english-way/aws-network.png)

**Angular frontend**

![English-way application homepage](docs/screenshots/english-way/application.png)

</details>

[Backend repository](https://github.com/maksim-web-dev/EnglishWayPlatform_SpringRest) · [Frontend repository](https://github.com/maksim-web-dev/EnglishWayPlatform_Angular)

