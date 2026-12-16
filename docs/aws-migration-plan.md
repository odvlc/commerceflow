# CommerceFlow AWS migration plan

<!-- TOC START -->

## Table of contents

- [Executive summary](#executive-summary)
- [Proposed AWS architecture](#proposed-aws-architecture)
- [Migration roadmap](#migration-roadmap)
  - [1. Establish the AWS foundation](#1-establish-the-aws-foundation)
  - [2. Migrate PostgreSQL to RDS](#2-migrate-postgresql-to-rds)
  - [3. Migrate Redis to ElastiCache](#3-migrate-redis-to-elasticache)
  - [4. Migrate Kafka to MSK](#4-migrate-kafka-to-msk)
  - [5. Migrate search to OpenSearch](#5-migrate-search-to-opensearch)
  - [6. Deploy applications to EKS](#6-deploy-applications-to-eks)
  - [7. Move authentication and the frontend](#7-move-authentication-and-the-frontend)
  - [8. Add observability and deployment automation](#8-add-observability-and-deployment-automation)
  - [9. Evaluate the optional AI migration](#9-evaluate-the-optional-ai-migration)
- [Expected project changes](#expected-project-changes)
- [Verification and cutover](#verification-and-cutover)
- [Cost and delivery estimates](#cost-and-delivery-estimates)
- [Assumptions and next step](#assumptions-and-next-step)

<!-- TOC END -->

## Executive summary

Start with **Amazon RDS for PostgreSQL**. CommerceFlow already hosts independently owned databases
on one PostgreSQL server. Moving the catalog first lets the team test networking, credentials,
TLS and Flyway before moving checkout state. Migrate the remaining dependencies separately so
that each change can be tested and rolled back.

This proposal builds on the [current architecture](architecture.md), Spring Boot services,
Docker images and Kubernetes manifests. Preserve local Compose and kind workflows, public REST
APIs, event contracts, database ownership and checkout saga semantics.

## Proposed AWS architecture

| Component | Current implementation | Proposed target | Effort |
|---|---|---|---|
| Relational data | PostgreSQL 18 | Amazon RDS for PostgreSQL | Low |
| Messaging | Apache Kafka | Amazon MSK | Medium |
| Carts and caching | Redis | Amazon ElastiCache for Valkey | Low–medium |
| Product search | Elasticsearch 9 | Amazon OpenSearch Service | High |
| Microservices | Docker and Kubernetes | Amazon EKS | Medium |
| Container images | Local registry or images | Amazon ECR | Low |
| API routing | Spring Cloud Gateway | Existing gateway behind an Application Load Balancer | Low |
| Authentication | Keycloak | Keycloak on EKS with RDS | Medium |
| React frontend | Container | Private S3 bucket and CloudFront | Low |
| Secrets | Environment files and Kubernetes Secrets | AWS Secrets Manager | Medium |
| Configuration | Environment variables | Systems Manager Parameter Store | Low |
| Logs | Container logs | CloudWatch Logs | Low |
| Metrics | Prometheus | Amazon Managed Service for Prometheus | Medium |
| Dashboards | Grafana | Amazon Managed Grafana | Low–medium |
| Tracing | Correlation IDs | OpenTelemetry and AWS X-Ray | Medium |
| DNS and certificates | Localhost | Route 53 and ACM | Low |
| Provisioning | Compose and Kustomize | Terraform and Kustomize | Medium |
| Optional AI | Local Ollama | Amazon Bedrock | High |

```mermaid
flowchart TB
    Browser --> DNS[Route 53] --> CDN[CloudFront]
    CDN --> S3[Private S3 React frontend]
    CDN --> ALB[Application Load Balancer]
    subgraph VPC[AWS VPC]
        subgraph EKS[Amazon EKS workloads]
            Gateway[Spring Cloud Gateway]
            Auth[Keycloak]
            Gateway --> Catalog
            Gateway --> Cart
            Gateway --> Order
            Gateway --> Inventory
            Gateway --> Payment
            Gateway --> Notification
            Order -->|Fresh prices| Catalog
        end
        ALB --> Gateway
        ALB --> Auth
        Catalog --> RDS[(RDS PostgreSQL)]
        Inventory --> RDS
        Payment --> RDS
        Order --> RDS
        Notification --> RDS
        Auth --> RDS
        Catalog --> Cache[(ElastiCache catalog)]
        Cart --> Carts[(ElastiCache carts)]
        Catalog --> Search[(OpenSearch)]
        Catalog <--> Kafka[Amazon MSK]
        Order <--> Kafka
        Inventory <--> Kafka
        Payment <--> Kafka
        Kafka --> Notification
    end
    ECR[Amazon ECR] --> EKS
    EKS --> Secrets[Secrets Manager]
    EKS --> Monitoring[CloudWatch and Prometheus]
```

## Migration roadmap

These milestones cover a future AWS deployment. They supplement the existing
[implementation phases](../PLAN.md). Run compilation, local regression tests and relevant AWS
integration tests at each milestone. Record actual results and unresolved blockers separately.

### 1. Establish the AWS foundation

- Define reusable Terraform modules for networking, security, databases and compute.
- Use a VPC spanning multiple Availability Zones with private application and data subnets.
  Define security groups, workload identities, encryption, secret access and budget alerts.
- Add an AWS Spring configuration profile and separate development and production settings.
  Provide a private network path for migration rehearsals and tests.

**Exit criteria** — Infrastructure definitions validate, contain no credentials and leave local
defaults intact.

### 2. Migrate PostgreSQL to RDS

- Start with [RDS for PostgreSQL](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_PostgreSQL.html).
  Check engine version and extension availability in the target region. Revisit Aurora PostgreSQL
  if measured scaling or availability requirements justify a change.
- Retain separate databases and roles for catalog, order, inventory, payment, notification,
  Keycloak and, optionally, AI. Adapt initialization to RDS privileges and preserve applied
  Flyway migrations and checksums.
- Reuse `DB_URL`, `DB_USERNAME` and `DB_PASSWORD`. Verify TLS certificates, bound aggregate
  connection pools across replicas, enable automated backups and use Multi-AZ for production.
- Pilot catalog first. Coordinate the inventory, order, payment, notification and Keycloak
  migrations using the cutover procedure below.

**Exit criteria** — Flyway validation, integration tests, restore rehearsal and concurrent
reservation tests pass.

### 3. Migrate Redis to ElastiCache

- Start with a non-sharded replication group. Configure authentication and
  [TLS](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/in-transit-encryption.html).
  Isolate carts from disposable catalog cache entries in production.
- Verify both keys in the cart Lua operations retain their customer hash tag. Preserve atomic
  mutations, revisions, request deduplication and expiration.

**Exit criteria** — Concurrent updates, retries and expiration work. During outages catalog
reads fall back to PostgreSQL and cart operations fail explicitly.

### 4. Migrate Kafka to MSK

- Extend the shared `MessagingConfiguration` to configure TLS and
  [MSK IAM authentication](https://docs.aws.amazon.com/msk/latest/developerguide/configure-clients-for-iam-access-control.html)
  for producers, consumers and administration clients.
- Provision production topics separately from the local single-replica defaults. Set replication
  and durability policies for the target cluster. Preserve partition keys, consumer groups,
  message contracts, bounded retries and dead letters.
- Keep the transactional outbox, broker acknowledgment before marking delivery and transactional
  consumer deduplication.

**Exit criteria** — Checkout succeeds, replay produces no duplicate business effects and
pending events survive broker outages.

### 5. Migrate search to OpenSearch

The catalog uses the Elasticsearch Java client directly. This is the largest application
compatibility risk.

- Introduce an internal product-search interface with the existing local Elasticsearch
  implementation and an AWS implementation using a
  [supported OpenSearch client](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/samplecode.html),
  IAM permissions and signed requests.
- Port mappings, aliases, queries, filters and sorting. Rebuild from PostgreSQL, catch up on
  catalog events and compare results before switching reads. Keep pricing authoritative in PostgreSQL.

**Exit criteria** — Search parity, event synchronization, rebuild and outage recovery tests pass.

### 6. Deploy applications to EKS

- Publish immutable images to ECR. Extract reusable application manifests and add AWS Kustomize
  overlays that exclude local infrastructure containers.
- Configure workload identities, internal DNS, network policies, AWS Load Balancer Controller,
  autoscaling, resource limits, disruption budgets and health probes.
- Retain Spring Cloud Gateway for application routing.

**Exit criteria** — All seven core applications deploy independently, communicate privately
and recover from rolling restarts.

### 7. Move authentication and the frontend

- Run Keycloak in production mode with its own RDS database. Configure HTTPS issuer URLs,
  redirect URIs, authenticated internal calls and frontend build settings.
- Preserve PKCE, per-service JWT validation, roles and customer ownership checks.
  Evaluate Cognito separately if identity requirements change.
- Serve React from private S3 through CloudFront. Configure Route 53 and ACM.
  Disable caching for authenticated API and identity routes.

**Exit criteria** — Login, logout, token validation, administrator permissions and customer
order isolation pass end-to-end tests.

### 8. Add observability and deployment automation

- Centralize structured logs in CloudWatch. Retain Micrometer metrics and Grafana dashboards
  with managed Prometheus and Grafana. Add OpenTelemetry tracing.
- Alert on database saturation, Kafka lag, outbox backlog, stalled sagas and application failures.
- Extend CI with OIDC access, ECR publishing, deployment checks, production approval and rollback.

**Exit criteria** — Operators can trace a checkout, trigger test alerts and roll back an application release.

### 9. Evaluate the optional AI migration

Evaluate Bedrock for generation and embeddings, OpenSearch for retrieval, RDS for AI state
and S3 for source documents. Rebuild vector indexes when changing embedding models.
Preserve [AI security controls](ai-security.md), tool authorization, execution limits and
explicit cart confirmation.

**Exit criteria** — The [AI evaluation suite](ai-evaluation.md) passes and checkout remains
independent of inference availability.

## Expected project changes

Proposed additions alongside existing local infrastructure:

```text
infra/aws/
├── terraform/
│   ├── modules/
│   │   ├── networking/
│   │   ├── security/
│   │   ├── rds/
│   │   ├── elasticache/
│   │   ├── msk/
│   │   ├── opensearch/
│   │   ├── eks/
│   │   └── observability/
│   └── environments/
│       ├── dev/
│       └── prod/
└── kustomize/
docs/
├── aws-architecture.md
├── aws-migration.md
├── aws-operations.md
└── aws-costs.md
```

| Module | Expected changes | Effort |
|---|---|---|
| contracts | Preserve message DTOs | Minimal |
| service-support | Kafka authentication and configuration | Medium |
| catalog-service | Search adapter, cache TLS and database configuration | High |
| cart-service | Redis security and script compatibility | Medium |
| order-service, inventory-service, payment-service, notification-service | Database, messaging and service endpoints | Low |
| api-gateway | Routing, issuer and deployment configuration | Low |
| frontend | Authentication URLs and static hosting | Low |
| ai-service | Model provider and search integration | High |

## Verification and cutover

| Scenario | Required outcome |
|---|---|
| 100 concurrent single-unit reservations against stock 10 | Exactly 10 succeed |
| Successful checkout | Order confirmed |
| Declined payment | Inventory released |
| Late or uncertain payment | Reconciliation and compensation complete |
| Kafka outage | Outbox retained and delivered after recovery |
| Duplicate delivery | No duplicate business operation |
| Redis outage | Catalog fallback and explicit cart failure |
| Search outage | Search fails explicitly while checkout remains available |
| RDS failover | Connections recover safely |
| Pod restart | Persisted saga resumes correctly |
| Unauthorized order access | Access denied |
| Database restore | Business state and migration history verified |

For existing persistent data, rehearse a maintenance-window cutover.

1. Pause incoming writes, drain event processing and record outstanding sagas and consumer positions.
2. Stop writers, back up databases and preserve active carts with request history and remaining TTLs.
3. Restore into the target environment. Validate row counts, balances, stock, migration history,
   outbox and consumer markers. Rebuild search and verify event continuity.
4. Run smoke tests and switch traffic only after validation. Keep the source environment intact.
5. Before new writes, rollback can return traffic to the source. After new writes, pause traffic
   and reconcile changed records and events before switching back.

## Cost and delivery estimates

| Cumulative stage | Relative cost |
|---|---|
| RDS and Secrets Manager pilot | Low |
| Add ElastiCache | Low–medium |
| Add MSK | Medium–high |
| Add OpenSearch | High |
| Add EKS, networking and monitoring | High |

Prepare a region-specific AWS Pricing Calculator estimate before provisioning. Include idle
capacity, networking, backups, storage and monitoring. Keep routine development local.

| Milestone | Engineering days |
|---|---:|
| Foundation and Terraform | 3–5 |
| RDS | 2–4 |
| ElastiCache | 1–3 |
| MSK | 3–5 |
| OpenSearch | 4–7 |
| EKS | 4–7 |
| Authentication and frontend | 2–4 |
| Observability and CI/CD | 3–5 |
| Failure testing and migration rehearsal | 4–6 |
| **Total** | **26–46** |

These preliminary estimates assume one engineer familiar with CommerceFlow. They exclude
optional AI work and production compliance certification.

## Assumptions and next step

EKS and Terraform are proposed defaults for a staged, production-capable deployment.
The [product specification](../CODEX_PROMPT.md) currently prohibits paid cloud resources.
Update the specification and obtain explicit authorization before provisioning or deploying remotely.

This plan records a static review. AWS compatibility and runtime behavior remain unverified.
The first implementation milestone is the infrastructure foundation followed by the catalog RDS pilot.
