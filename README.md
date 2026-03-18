# Nestra - Personal Finance Tracker

>A full-stack personal finance SaaS platform for tracking transactions, budgets, goals, and reports. Built with React, Node.js/Express, and PostgreSQL on AWS.

---

## Table of Contents

- [Architecture Overview](#architecture-overview)
- [Layer Breakdown](#layer-breakdown)
  - [Presentation Layer - React](#1-presentation-layer---react)
  - [API Gateway](#2-api-gateway)
  - [Business Logic Layer - Node.js + Express.js](#3-business-logic-layer---nodejs--expressjs)
  - [Persistence Layer](#4-persistence-layer)
  - [Deployment Layer - AWS](#5-deployment-layer---aws)
  - [Observability & CI/CD](#6-observability--cicd)
- [Tech Stack](#tech-stack)

---

## Architecture Overview

Nestra is structured as a layered, decoupled architecture across six distinct layers from presentation down through API gateway, business logic, data storage, cloud infrastructure, and observability.

```
                                
┌─────────────────────────────────────────────────────────────────────┐
│          PRESENTATION LAYER - React                                 │
│   Login · Dashboard · Transactions · Budgets · Reports · Profile    │
│   Redux + React Query (state) · Axios (JWT interceptor) .Chart.js   │     
└───────────────────────────────┬─────────────────────────────────────┘
                         HTTPS / REST
┌───────────────────────────────▼─────────────────────────────────────┐
│                         API GATEWAY                                 │
│    JWT auth · Rate limiting (100 req/min) · CORS · Routing          │
└───────────────────────────────┬─────────────────────────────────────┘
                        Validated request
┌───────────────────────────────▼─────────────────────────────────────┐
│         APPLICATION LAYER - Node.js + Express.js                    │
│  Auth · Transactions · Budgets · Reports · Notifications · Users    │
│            Prisma ORM - type-safe DB queries + migrations           │
└──────┬──────────────┬──────────────┬──────────────┬─────────────────┘
       │ SQL queries  │ Cache session│ Async jobs   │ Store files
       ▼              ▼              ▼              ▼
┌─────────────────────────────────────────────────────────────────────┐
│              PERSISTENCE LAYER - PostreSQL                          │
│          PostgreSQL . Redis . BullMQ . AWS S3                       │
│        Primary DB . Session . Job queues . Files/PDFs               │
└───────────────────────────────┬─────────────────────────────────────┘
                                │
┌───────────────────────────────▼─────────────────────────────────────┐
│              DEPLOYMENT LAYER - Amazon Web Services                 │
│    CloudFront + S3 · EC2 + Nginx · AWS RDS · Docker + ECR           │
└───────────────────────────────┬─────────────────────────────────────┘
                                │
┌───────────────────────────────▼─────────────────────────────────────┐
│                    OBSERVABILITY & CI/CD                            │
│     GitHub Actions . AWS CloudWatch · Swagger / OpenAPI             │
└─────────────────────────────────────────────────────────────────────┘
```

---
 
## Layer Breakdown

### 1. Presentation Layer - React

The frontend is a single-page application composed of six main views:

| Page | Description |
|---|---|
| **Login** | Sign in / Sign up with client-side validation |
| **Dashboard** | Charts and summary cards for financial overview |
| **Transactions** | Sortable/filterable table with OCR receipt scanning |
| **Budgets** | Budget progress bars, spending limits, and alerts |
| **Reports** | Financial insights with CSV/PDF export |
| **Profile** | User settings and preferences |

**Frontend infrastructure:**

- **Global state** - Redux + React Query for server state (caching, revalidation)
- **HTTP client** - Axios with JWT interceptor and centralised error handling
- **Charts** - Chart.js for dashboard visualisations

---

### 2. API Gateway

All requests from the React app pass through a gateway layer before reaching business logic:

| Middleware | Detail |
|---|---|
| **JWT auth middleware** | Validates Bearer tokens on all protected routes |
| **Rate limiting** | 100 requests per minute per client |
| **CORS policy handler** | Restricts cross-origin access to allowed domains |
| **Request routing + validation** | Routes to the correct service; validates payload shape |

---

### 3. Business Logic Layer - Node.js + Express.js

The core backend is built with **Node.js and Express**, structured into focused services:

**Core services:**

| Service | Responsibilities |
|---|---|
| **Auth service** | JWT signing, bcrypt password hashing, session management |
| **Transaction service** | CRUD operations, pagination, search |
| **Budget service** | Budget rules, spending limits, alert triggers |
| **Reports service** | PDF generation, CSV export |
| **Notifications service** | Budget alerts, monthly email summaries |
| **User service** | Profile management, preferences, avatar uploads |

**Supporting engines:**

- **OCR receipt scanner** - extracts transaction data from uploaded receipt images
- **Auto-categorisation engine (ML)** - classifies transactions into spending categories
- **Recurring jobs (node-cron)** - scheduled tasks for reports, syncs, and reminders
- **Goals tracking engine** - monitors savings targets and progress

**Data access:** All database interaction goes through **Prisma ORM**, providing type-safe queries and managed schema migrations.

---

### 4. Persistence Layer

| Store | Role |
|---|---|
| **PostgreSQL** | Primary relational database for users, transactions, budgets, categories, and goals |
| **Redis** | Session cache, dashboard summary caching, TTL-based invalidation |
| **BullMQ** | Async job queues for email dispatch, PDF generation, and bank sync |
| **AWS S3** | Object storage for receipt images, exported PDF reports, and avatar photos |

---

### 5. Deployment Layer - AWS

| Service | Purpose |
|---|---|
| **CloudFront + S3** | CDN hosting for the React SPA and static asset delivery |
| **EC2 + Nginx** | Node.js API server with reverse proxy and SSL termination |
| **AWS RDS** | Managed PostgreSQL with automated backups and failover |
| **Docker + ECR** | Containerised services ensuring dev/prod environment parity |

---

### 6. Observability & CI/CD

| Tool | Purpose |
|---|---|
| **GitHub Actions** | CI/CD pipeline: Test → Build → Deploy |
| **Sentry** | Error tracking across frontend and backend with alert notifications |
| **AWS CloudWatch** | Server logs, metrics, and uptime monitoring |
| **Swagger / OpenAPI** | Auto-generated API documentation with interactive endpoint testing |

---

## Tech Stack

| Layer | Technology |
|---|---|
| **Frontend** | React, React Router v6, TypeScript |
| **State management** | Redux, React Query |
| **HTTP client** | Axios (JWT interceptor) |
| **Charts** | Chart.js |
| **Backend** | Node.js, Express.js |
| **ORM** | Prisma |
| **Primary database** | PostgreSQL (AWS RDS) |
| **Cache** | Redis |
| **Job queues** | BullMQ |
| **File storage** | AWS S3 |
| **Auth** | JWT (access 15 min + refresh 7 days), bcrypt |
| **CDN** | AWS CloudFront |
| **Server** | AWS EC2 + Nginx |
| **Containers** | Docker + AWS ECR |
| **CI/CD** | GitHub Actions |
| **Monitoring** | AWS CloudWatch |
| **API docs** | Swagger / OpenAPI |

---