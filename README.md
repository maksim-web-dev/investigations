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

### [Performance Testing & Observability](https://github.com/maksim-web-dev/performance-testing)

A performance engineering investigation using GoShop's Kotlin/Spring Boot pricing microservice, deployed as three replicas in a local Kubernetes cluster. The project combines k6 load and stress tests with a custom 34-panel Grafana dashboard to identify performance bottlenecks before optimization.

**Stack:** Kotlin, Java 21, Spring Boot, PostgreSQL, HikariCP, Tomcat, Docker, Kubernetes (kind), Helm, Grafana k6, Prometheus, Micrometer and Grafana.

**Learning focus:** Load testing with constant arrival rates, throughput and latency percentiles (p50/p95/p99), traffic distribution across Kubernetes pods, Prometheus Remote Write, JVM and garbage collection monitoring, database connection-pool contention and resource saturation.

**Selected results (60-second local tests):**

- **1,000 RPS** — all test criteria passed, 2.33 ms client p95, 0% HTTP failures and zero dropped iterations.
- **4,305.94 RPS** — highest measured average throughput at a target of 5,000 RPS; the test failed because 13.84% of scheduled iterations were dropped.
- **10,000 RPS target** — stress test exposed load-generator VU exhaustion and shared CPU pressure; actual average throughput was 3,958.95 RPS.

These results are from a shared local environment, not a production capacity benchmark.

**Grafana — HTTP throughput, per-pod traffic and latency (5,000 RPS target)**

![Grafana HTTP monitoring at 5,000 target RPS](docs/screenshots/performance-testing/http-monitoring.png)

<details>
<summary>Stress test dashboards — 10,000 RPS target</summary>

![Server latency, throughput and infrastructure CPU](docs/screenshots/performance-testing/stress-http-cpu.png)

![Client vs server p95, virtual users, dropped iterations and HTTP error rate](docs/screenshots/performance-testing/stress-k6.png)

</details>

[Source code, methodology and full test results](https://github.com/maksim-web-dev/performance-testing)

### [kub-helm — Zero-Downtime Deployment Demo](https://github.com/maksim-web-dev/kub-helm)

A hands-on Kubernetes deployment experiment exploring service availability during rolling updates and failed releases. A Python FastAPI application runs as three replicas in a local k3s cluster, while k6 generates load and Grafana monitors traffic, errors and latency.

**Stack:** Kubernetes (k3s), Docker, Traefik, Python, FastAPI, Prometheus, Grafana, k6, GitHub Actions and GitHub Container Registry (GHCR).

**Learning focus:** RollingUpdate strategies, readiness probes, graceful shutdown with preStop hooks and SIGTERM handling, ingress traffic routing, rollback and monitoring deployment behavior under load.

**Experimental results (local environment, target 1,000 RPS):**

- **Rolling update:** traffic continued during pod replacement, with approximately 0.05% HTTP 5xx errors reported in the project documentation, below the configured 1% error threshold.
- **Failed deployment:** readiness checks prevented the broken replica from receiving any traffic; the three healthy replicas continued serving requests, and the failed rollout was reverted.

The rolling update demonstrates near-zero downtime under the tested conditions, not a guarantee of zero failed requests.

**Grafana — rolling update under load**

![Rolling update under a target of 1,000 RPS](docs/screenshots/kub-helm/rolling-update.png)

<details>
<summary>Failed deployment and rollback</summary>

![Grafana monitoring during a failed deployment](docs/screenshots/kub-helm/failed-deployment.png)

</details>

[Source code, deployment methodology and test results](https://github.com/maksim-web-dev/kub-helm)

