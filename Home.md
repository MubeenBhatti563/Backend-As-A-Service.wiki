# BaaS Platform — Foundation and Development Roadmap

> A living reference for the platform’s proposed architecture, engineering principles, and implementation sequence. This page describes plans and recommendations; it does not imply that every listed feature has already been implemented.

## Contents

<details>
<summary>Show the roadmap contents</summary>

1. [Project Overview](#1-project-overview)
2. [Technology Stack](#2-technology-stack)
3. [Technologies to Defer](#3-technologies-not-required-initially)
4. [High-Level Architecture](#4-high-level-architecture)
5. [Development Principles](#5-development-principles)
6. [Phase 1 — Product Definition](#6-phase-1--product-definition)
7. [Phase 2 — Repository Setup](#7-phase-2--repository-setup)
8. [Project Structure](#8-project-structure)
9. [Documentation Structure](#9-documentation-structure)
10. [Architecture Decision Records](#10-architecture-decision-records)
11. [Phase 3 — Architecture Design](#11-phase-3--architecture-design)
12. [Domain Model](#12-domain-model)
13. [Entity Relationship Diagram](#13-entity-relationship-diagram)
14. [Authentication Architecture](#14-authentication-architecture)
15. [Multi-Tenancy](#15-multi-tenancy)
16. [Platform and Customer Data](#16-important-database-separation)
17. [ORM Strategy](#17-orm-strategy)
18. [Phase 4 — Infrastructure Foundation](#18-phase-4--infrastructure-foundation)
19. [Environment Configuration](#19-environment-configuration)
20. [Phase 5 — Code Quality](#20-phase-5--code-quality)
21. [Git Conventions](#21-git-conventions)
22. [Phase 6 — Testing and Quality](#22-phase-6--testing-and-quality)
23. [Tenant Isolation Testing](#23-tenant-isolation-testing)
24. [Audit Logging](#24-audit-logging)
25. [Observability](#25-observability)
26. [CI Pipeline](#26-ci-pipeline)
27. [Phase 7 — Feature Development](#27-phase-7--feature-development)
28. [Workspace Management](#28-feature-2--workspace-management)
29. [Database Management](#29-feature-3--database-management)
30. [Automatic REST API Generation](#30-feature-4--automatic-rest-api-generation)
31. [Realtime](#31-feature-5--realtime)
32. [File Storage](#32-feature-6--file-storage)
33. [Server-Side Functions](#33-feature-7--server-side-functions)
34. [Monitoring and Usage](#34-feature-8--monitoring-and-usage)
35. [AI Backend Assistant](#35-feature-9--ai-backend-assistant)
36. [Recommended Feature Order](#36-recommended-feature-order)
37. [Final Development Roadmap](#37-final-development-roadmap)
38. [Core Development Rule](#38-core-development-rule)
39. [Architecture Goal](#39-architecture-goal)

</details>

## 1. Project Overview

This project is an AI-featured Backend-as-a-Service (BaaS) platform designed to provide developers with backend infrastructure through a developer dashboard and automatically generated APIs.

The platform will provide:

* Authentication and authorization
* Multi-tenancy
* Workspace management
* Database management
* Automatic REST API generation
* Realtime communication
* File storage
* Server-side functions
* Usage monitoring
* AI-assisted backend configuration
* Developer dashboard

The project will initially use a **modular monolith architecture** rather than microservices.

The goal is to build a clean, maintainable architecture that can scale later without introducing unnecessary infrastructure complexity during development.

---

## 2. Technology Stack

| Area                | Technology                    | Purpose                                 |
| ------------------- | ----------------------------- | --------------------------------------- |
| Frontend            | Next.js + TypeScript          | Developer dashboard                     |
| UI                  | MUI                           | Consistent professional UI              |
| Backend             | NestJS + TypeScript           | Main BaaS API                           |
| HTTP Adapter        | Fastify                       | HTTP server                             |
| ORM                 | Prisma                        | Platform database access and migrations |
| Database            | PostgreSQL                    | Primary relational database             |
| Cache               | Redis                         | Cache, rate limiting, temporary data    |
| Realtime            | Socket.IO / WebSockets        | Realtime communication                  |
| Authentication      | JWT + HttpOnly Refresh Cookie | Authentication                          |
| Password Hashing    | Argon2                        | Secure password hashing                 |
| Validation          | Zod / nestjs-zod              | Request and configuration validation    |
| API Documentation   | Swagger / OpenAPI             | API documentation                       |
| File Storage        | S3-compatible storage         | File/object storage                     |
| Development Storage | MinIO                         | Local S3-compatible storage             |
| Background Jobs     | BullMQ + Redis                | Asynchronous processing                 |
| AI                  | LLM Provider                  | AI backend assistant                    |
| Containers          | Docker + Docker Compose       | Development infrastructure              |
| Testing             | Jest + Supertest              | Unit/integration/API testing            |
| E2E                 | Playwright                    | End-to-end testing                      |
| Git Hooks           | Husky + lint-staged           | Pre-commit quality checks               |
| Linting             | ESLint                        | Code quality                            |
| Formatting          | Prettier                      | Consistent formatting                   |
| CI                  | GitHub Actions                | Automated validation                    |
| HTTP Client         | Axios                         | Frontend → Backend communication        |
| Client State        | Zustand                       | Authentication/UI state                 |
| Server State        | TanStack Query                | API/server state                        |
| Forms               | React Hook Form + Zod         | Form management and validation          |

---

## 3. Technologies Not Required Initially

The project should avoid adding technologies simply because they are associated with large-scale systems.

The following are **not required for the MVP**:

* Kubernetes
* Kafka
* Microservices
* GraphQL
* Elasticsearch
* Turborepo
* Service mesh
* Terraform
* Prometheus
* Grafana
* OpenTelemetry

These can be considered later if an actual requirement appears.

The objective is to demonstrate an understanding of scalable architecture without spending most of the project implementing infrastructure.

---

## 4. High-Level Architecture

```text
                    ┌─────────────────────┐
                    │      Next.js        │
                    │   Developer Panel   │
                    └──────────┬──────────┘
                               │
                         Axios / HTTPS
                               │
                    ┌──────────▼──────────┐
                    │       NestJS        │
                    │    BaaS Backend     │
                    ├─────────────────────┤
                    │ Auth                │
                    │ Tenants             │
                    │ Workspaces          │
                    │ Database Management │
                    │ API Generator       │
                    │ Realtime            │
                    │ Storage             │
                    │ Functions           │
                    │ AI Assistant        │
                    │ Monitoring           │
                    │ Audit               │
                    └─────┬──────┬────────┘
                          │      │
             ┌────────────┘      └─────────────┐
             ▼                                 ▼
      ┌──────────────┐                  ┌──────────────┐
      │ PostgreSQL   │                  │    Redis     │
      └──────────────┘                  └──────────────┘
                                               │
                                               ▼
                                          BullMQ Jobs

                    ┌─────────────────────┐
                    │ S3-Compatible       │
                    │ Object Storage      │
                    └─────────────────────┘
```

---

## 5. Development Principles

The project should follow these principles:

1. Keep the architecture simple.
2. Document important decisions.
3. Design before implementing complex features.
4. Keep modules separated by responsibility.
5. Validate input at the application boundary.
6. Enforce authorization on the backend.
7. Never trust tenant/workspace identifiers from the client.
8. Keep customer data isolated.
9. Test security-critical functionality.
10. Avoid premature optimization.
11. Prefer maintainability over unnecessary complexity.
12. Build the system so individual modules can be extracted later if required.

The main development cycle is:

```text
Decide
   ↓
Document
   ↓
Design
   ↓
Implement
   ↓
Test
   ↓
Refactor
   ↓
Commit
```

---

## 6. Phase 1 — Product Definition

Before implementing major functionality, define the product.

### Tasks

* [ ] Define the exact problem
* [ ] Define target users
* [ ] Define MVP features
* [ ] Define non-MVP features
* [ ] Define success criteria
* [ ] Define major user journeys
* [ ] Define project limitations
* [ ] Define FYP scope

### Example User Journey

```text
Developer registers
        ↓
Creates organization / tenant
        ↓
Creates workspace
        ↓
Creates database/project
        ↓
Defines tables
        ↓
BaaS generates APIs
        ↓
Developer consumes APIs
        ↓
Uses realtime / storage / functions
        ↓
AI assistant helps configure backend
```

The purpose of this phase is to prevent **feature creep**.

---

## 7. Phase 2 — Repository Setup

### Repository

Recommended repository name:

```text
baas-platform
```

Avoid unclear names such as:

```text
my-fyp-final-final
```

### Initial Tasks

* [ ] Create GitHub repository
* [ ] Clone repository
* [ ] Create `.gitignore`
* [ ] Create `README.md`
* [ ] Create `LICENSE`
* [ ] Create `.env.example`
* [ ] Create `CHANGELOG.md`
* [ ] Create `TODO.md`
* [ ] Create initial Git commit

---

## 8. Project Structure

The project should initially use a simple multi-directory structure rather than a monorepo.

```text
baas-platform/
│
├── frontend/
│   └── Next.js
│
├── backend/
│   └── NestJS
│
├── docs/
│
├── docker/
│
├── .github/
│   └── workflows/
│
├── .gitignore
├── README.md
├── CHANGELOG.md
├── TODO.md
└── docker-compose.yml
```

A monorepo should only be considered later if shared packages genuinely become necessary.

---

## 9. Documentation Structure

The `docs/` directory is the project's long-term architectural memory.

Recommended structure:

```text
docs/
│
├── architecture/
│   ├── overview.md
│   ├── backend.md
│   ├── frontend.md
│   ├── authentication.md
│   ├── multi-tenancy.md
│   ├── database.md
│   ├── api-generation.md
│   ├── realtime.md
│   ├── storage.md
│   ├── ai.md
│   └── monitoring.md
│
├── database/
│   ├── erd.md
│   └── schema.md
│
├── development/
│   ├── setup.md
│   ├── development.md
│   └── conventions.md
│
├── decisions/
│   ├── ADR-001-stack.md
│   ├── ADR-002-authentication.md
│   ├── ADR-003-multi-tenancy.md
│   └── ...
│
└── api/
    └── generated-api-design.md
```

Documentation should evolve together with the system.

---

## 10. Architecture Decision Records

An **ADR (Architecture Decision Record)** records important architectural decisions.

Each ADR should contain:

```text
Decision
Why we made it
Alternatives considered
Consequences
```

### Example

#### ADR-003: Use PostgreSQL

**Decision**

Use PostgreSQL as the primary relational database.

**Reasons**

* Strong relational data model
* Transactions
* Foreign-key constraints
* JSONB support
* Mature ecosystem
* Suitable for multi-tenant systems
* Strong Prisma support

**Alternatives**

* MongoDB
* MySQL

**Consequences**

* Requires relational schema design
* Provides strong consistency
* Prisma can be used for the platform database
* Dynamic BaaS data may require controlled SQL operations

---

## 11. Phase 3 — Architecture Design

Before implementing complex features, define the architecture.

### Tasks

* [ ] Define domain model
* [ ] Define entity relationships
* [ ] Create ERD
* [ ] Define system architecture
* [ ] Define backend architecture
* [ ] Define frontend architecture
* [ ] Define authentication architecture
* [ ] Define multi-tenancy architecture
* [ ] Define database architecture
* [ ] Define API architecture
* [ ] Create initial ADRs

---

## 12. Domain Model

Do not immediately create Prisma models.

First identify the business domain.

Initial conceptual model:

```text
User
 │
 ├── TenantMember
 │       │
 │       └── Tenant
 │             │
 │             ├── Workspace
 │             │      ├── Database
 │             │      ├── API
 │             │      ├── Function
 │             │      └── Storage
 │             │
 │             └── Usage
 │
 └── Session
```

The relationships should be understood before implementing the database schema.

---

## 13. Entity Relationship Diagram

The ERD should be created before implementing Prisma models.

Potential entities include:

```text
User
Tenant
TenantMember
Workspace
WorkspaceMember
Session
Database
DatabaseTable
DatabaseColumn
ApiEndpoint
ApiKey
StorageBucket
StorageObject
Function
UsageRecord
AuditLog
```

However, these entities should **not all be implemented on day one**.

Start with the foundation and expand the schema as features are implemented.

---

## 14. Authentication Architecture

Authentication should be designed before implementing the remaining platform features.

Conceptual flow:

```text
Register
   ↓
User
   ↓
Tenant
   ↓
TenantMember
   ↓
Workspace
   ↓
Login
   ↓
Access Token
+
Refresh Token
   ↓
Tenant / Workspace Context
```

Document:

* Access token
* Refresh token
* Refresh-token rotation
* Session management
* Session revocation
* HttpOnly cookies
* RBAC
* Tenant context
* Workspace context
* Rate limiting
* Password hashing
* Email verification
* Password reset

---

## 15. Multi-Tenancy

Multi-tenancy is a core architectural requirement.

A user may belong to multiple tenants.

```text
User
 │
 ├── Tenant A
 │      ├── Workspace 1
 │      └── Workspace 2
 │
 └── Tenant B
        └── Workspace 3
```

The backend must always verify:

```text
Authentication
      ↓
Tenant Context
      ↓
Workspace Context
      ↓
Authorization
      ↓
Resource Authorization
      ↓
Database Operation
```

Tenant and workspace slugs are intended for URLs.

Database operations should use trusted internal identifiers such as:

```text
tenantId
workspaceId
```

---

## 16. Important Database Separation

The BaaS conceptually contains two different categories of data.

### 16.1 Platform Database

The platform database stores information about the BaaS itself.

Examples:

```text
Users
Tenants
Tenant Members
Workspaces
Sessions
API Keys
Usage
Audit Logs
```

### 16.2 Customer / Project Data

Customer databases contain application data created by developers.

Examples:

```text
customers
products
orders
posts
comments
```

Conceptually:

```text
                 BaaS Platform
                      │
                 PostgreSQL
                      │
          ┌───────────┴───────────┐
          │                       │
    Platform DB             Customer Data
          │                       │
       Users                    Tables
       Tenants                  Records
       Workspaces               Relationships
       Sessions                 ...
```

This distinction is critical when implementing database management and automatic API generation.

---

## 17. ORM Strategy

Use:

```text
Prisma
```

for the **platform database**.

Do not attempt to dynamically generate Prisma models for every customer-created table.

For dynamic BaaS database operations, use controlled SQL/database operations where necessary.

Conceptually:

```text
Platform Database
        ↓
     Prisma

Customer Dynamic Data
        ↓
Controlled SQL / Database Layer
```

This keeps the platform schema strongly typed while allowing customers to dynamically create database structures.

---

## 18. Phase 4 — Infrastructure Foundation

Use Docker Compose for development infrastructure.

Initial services:

```text
Docker Compose
│
├── PostgreSQL
├── Redis
└── MinIO
```

Initially, Next.js and NestJS can run directly on the host machine.

This keeps resource usage lower during development.

Later, application containers can be introduced when needed.

---

## 19. Environment Configuration

Create:

```text
.env
.env.example
```

Never commit `.env`.

Example configuration:

```env
DATABASE_URL=
REDIS_URL=

JWT_ACCESS_SECRET=
JWT_REFRESH_SECRET=

FRONTEND_URL=
BACKEND_URL=

S3_ENDPOINT=
S3_ACCESS_KEY=
S3_SECRET_KEY=
S3_BUCKET=

AI_API_KEY=
```

Every environment variable should be documented.

---

## 20. Phase 5 — Code Quality

Configure these before significant feature development:

* [ ] ESLint
* [ ] Prettier
* [ ] Husky
* [ ] lint-staged
* [ ] TypeScript strict mode
* [ ] Environment validation
* [ ] Git conventions

Expected workflow:

```text
git commit
    ↓
lint
    ↓
format check
    ↓
tests
    ↓
commit
```

---

## 21. Git Conventions

Use Conventional Commits.

Examples:

```text
feat: add tenant creation
fix: prevent duplicate workspace slug
refactor: simplify auth service
docs: update authentication architecture
test: add tenant authorization tests
chore: update dependencies
```

For a solo project, keep branching simple:

```text
main
│
├── feature/authentication
├── feature/tenant-management
├── feature/api-generator
├── feature/realtime
└── feature/ai-assistant
```

`main + feature branches` is sufficient.

---

## 22. Phase 6 — Testing and Quality

Testing should focus on business-critical behavior rather than trivial code.

### Unit Testing

Use:

```text
Jest
```

Focus on:

* Authentication services
* Authorization logic
* Tenant logic
* Database services
* API generation logic
* Validation
* AI transformation logic

### API / Integration Testing

Use:

```text
Supertest
```

Test:

* Authentication endpoints
* Tenant endpoints
* Workspace endpoints
* Authorization
* Database operations
* Generated APIs

### E2E Testing

Use:

```text
Playwright
```

Test complete user flows such as:

```text
Register
    ↓
Login
    ↓
Create tenant
    ↓
Create workspace
    ↓
Create database
    ↓
Create table
    ↓
Generate API
    ↓
Consume API
```

---

## 23. Tenant Isolation Testing

Tenant isolation is one of the most important security requirements.

Example:

```text
Tenant A User
      ↓
Attempts to access
      ↓
Tenant B Resource
      ↓
MUST FAIL
```

Tests should verify:

* Tenant A cannot read Tenant B data.
* Tenant A cannot modify Tenant B data.
* Tenant A cannot delete Tenant B resources.
* Workspace access is verified.
* Roles are enforced.
* API keys cannot cross tenant boundaries.

---

## 24. Audit Logging

Add an `AuditLog` system early.

Example events:

```text
User created workspace
User changed member role
User created database
User created table
User generated API
User deleted table
User changed API configuration
User uploaded file
User deleted file
```

Conceptual model:

```text
AuditLog
├── actorId
├── tenantId
├── workspaceId
├── action
├── resource
├── resourceId
├── metadata
└── createdAt
```

Audit logging helps with:

* Security
* Debugging
* Accountability
* Administration
* FYP demonstration

---

## 25. Observability

Implement basic observability early.

Initial requirements:

```text
Structured logging
Request IDs
Centralized error handling
Audit logs
Basic metrics
```

Advanced observability can be added later:

```text
OpenTelemetry
Prometheus
Grafana
```

These are not required for the initial MVP.

---

## 26. CI Pipeline

GitHub Actions should initially perform:

```text
Push / Pull Request
        ↓
Install dependencies
        ↓
Lint
        ↓
Type check
        ↓
Unit tests
        ↓
Build
```

Later extend it:

```text
        ↓
Integration tests
        ↓
E2E tests
        ↓
Docker build
        ↓
Deployment
```

Deployment automation does not need to be implemented on day one.

---

## 27. Phase 7 — Feature Development

Features should be implemented in dependency order.

### Feature 1 — Identity & Tenant Foundation

Build:

```text
User
 ↓
Authentication
 ↓
Session
 ↓
Tenant
 ↓
TenantMember
 ↓
Workspace
```

Required functionality:

* Registration
* Login
* Logout
* Refresh tokens
* Session management
* Email verification
* Password reset
* RBAC
* Tenant creation
* Tenant membership
* Workspace creation

---

## 28. Feature 2 — Workspace Management

Implement:

```text
Create workspace
Rename workspace
Delete workspace
List workspaces
Invite members
Remove members
Change member roles
```

Workspace URLs can use:

```text
/{tenantSlug}/{workspaceSlug}/dashboard
```

while database operations use:

```text
tenantId
workspaceId
```

---

## 29. Feature 3 — Database Management

Implement the ability for developers to:

```text
Create database/project
Create tables
Create columns
Define data types
Define relationships
Define constraints
Create indexes
Modify schemas
Delete tables
```

This is where the distinction between the platform database and customer data becomes especially important.

---

## 30. Feature 4 — Automatic REST API Generation

The platform should generate APIs from customer database schemas.

Conceptually:

```text
Database Schema
      ↓
API Generator
      ↓
Routes
      ↓
Validation
      ↓
Authorization
      ↓
CRUD Operations
```

Example:

```text
customers table
      ↓
GET    /customers
GET    /customers/:id
POST   /customers
PATCH  /customers/:id
DELETE /customers/:id
```

Generated APIs should include:

* Validation
* Authentication
* Authorization
* Tenant isolation
* Workspace isolation
* Error handling
* Documentation

---

## 31. Feature 5 — Realtime

Implement realtime events using:

```text
WebSockets / Socket.IO
```

Potential events:

```text
record.created
record.updated
record.deleted
```

Conceptually:

```text
Database Change
      ↓
Event System
      ↓
WebSocket
      ↓
Connected Clients
```

Redis can later be used for coordination when multiple backend instances exist.

---

## 32. Feature 6 — File Storage

Use:

```text
S3-compatible object storage
```

Development:

```text
MinIO
```

Production:

```text
S3-compatible provider
```

Store:

```text
Actual file
    ↓
Object Storage

File metadata
    ↓
PostgreSQL
```

PostgreSQL should not be used as the primary storage location for large files.

---

## 33. Feature 7 — Server-Side Functions

Allow developers to define custom backend logic.

Conceptually:

```text
Developer Function
        ↓
Execution System
        ↓
Authorization
        ↓
Execution
        ↓
Result
```

This should initially be treated as a secondary/stretch feature because secure arbitrary code execution introduces significant complexity.

---

## 34. Feature 8 — Monitoring and Usage

Track metrics such as:

```text
API requests
API errors
Response times
Database usage
Storage usage
Bandwidth
Function executions
AI requests
```

Example:

```text
Request
   ↓
API
   ↓
Usage Recorder
   ↓
Redis / Queue
   ↓
Usage Aggregation
   ↓
PostgreSQL
   ↓
Dashboard
```

High-frequency usage aggregation can later be moved to asynchronous jobs.

---

## 35. Feature 9 — AI Backend Assistant

The AI assistant should be implemented after the core BaaS infrastructure is stable.

Conceptual flow:

```text
Natural Language
       ↓
LLM
       ↓
Structured Output
       ↓
Zod Validation
       ↓
Authorization
       ↓
BaaS Operation
       ↓
Database / API / Configuration
```

Example:

```text
"Create a products table with
name, price and stock."
```

The AI should produce structured instructions rather than unrestricted SQL.

Example conceptual output:

```json
{
  "operation": "create_table",
  "table": "products",
  "columns": [
    {
      "name": "name",
      "type": "string"
    },
    {
      "name": "price",
      "type": "decimal"
    },
    {
      "name": "stock",
      "type": "integer"
    }
  ]
}
```

The backend then validates and authorizes the operation before executing it.

**The LLM must never be treated as a trusted database administrator.**

---

## 36. Recommended Feature Order

The final implementation order is:

```text
1. Authentication
       ↓
2. Tenant Management
       ↓
3. Workspace Management
       ↓
4. Database Management
       ↓
5. API Generation
       ↓
6. Realtime
       ↓
7. Storage
       ↓
8. Functions
       ↓
9. Monitoring
       ↓
10. AI Assistant
```

Do not begin the project with:

```text
AI
API Generator
Microservices
Kubernetes
Kafka
```

The foundation should come first.

---

## 37. Final Development Roadmap

```text
PHASE 1 — PRODUCT
│
├── Define problem
├── Define users
├── Define MVP
├── Define non-MVP
├── Define user journeys
└── Define success criteria
        │
        ▼
PHASE 2 — REPOSITORY
│
├── GitHub
├── README
├── LICENSE
├── .gitignore
├── .env.example
├── docs/
├── TODO
└── CHANGELOG
        │
        ▼
PHASE 3 — ARCHITECTURE
│
├── Domain model
├── ERD
├── System architecture
├── Authentication architecture
├── Multi-tenancy architecture
├── Database architecture
├── API architecture
└── ADRs
        │
        ▼
PHASE 4 — FOUNDATION
│
├── Next.js
├── NestJS
├── PostgreSQL
├── Prisma
├── Redis
├── Docker
├── ESLint
├── Prettier
├── Husky
├── Environment configuration
└── Git conventions
        │
        ▼
PHASE 5 — QUALITY
│
├── Jest
├── Supertest
├── Playwright
├── GitHub Actions
├── Logging
├── Error handling
├── Audit logging
└── Tenant isolation tests
        │
        ▼
PHASE 6 — DEVELOPMENT
│
├── Authentication
├── Tenant management
├── Workspace management
├── Database management
├── API generation
├── Realtime
├── Storage
├── Functions
├── Monitoring
└── AI Assistant
        │
        ▼
PHASE 7 — POLISH
│
├── Security review
├── Performance review
├── Documentation
├── Testing
├── Docker production build
├── Deployment
└── FYP report / demo
```

---

## 38. Core Development Rule

The project should follow:

> **Decide → Document → Design → Implement → Test → Refactor → Commit**

For every major feature:

```text
Requirements
      ↓
Architecture / ADR
      ↓
Database changes
      ↓
Implementation
      ↓
Tests
      ↓
Documentation
      ↓
Changelog
      ↓
Git commit
```

Example:

```text
API Generator

1. Define requirements
        ↓
2. Create API-generator ADR
        ↓
3. Design architecture
        ↓
4. Design database changes
        ↓
5. Implement
        ↓
6. Write tests
        ↓
7. Update documentation
        ↓
8. Update CHANGELOG
        ↓
9. Commit
```

This workflow should be maintained throughout the project.

---

## 39. Architecture Goal

The objective is **not** to build the most complicated system possible.

The objective is to build a system that demonstrates:

* Good software engineering
* Clean architecture
* Strong security
* Multi-tenant isolation
* Database design
* API design
* Realtime systems
* Background processing
* AI integration
* Testing
* CI/CD
* Documentation
* Scalability principles

Start with a modular monolith and a small number of services.

Scale the architecture only when an actual requirement justifies it.

**Build simple first. Design for growth. Avoid premature complexity.**