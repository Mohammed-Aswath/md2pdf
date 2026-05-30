# Aqademiq Architecture Document

## Chapter 1 — Architecture Overview

Version: 1.0

Status: Proposed Architecture

Audience:

- Founders
- Backend Engineers
- Frontend Engineers
- DevOps Engineers
- Technical Mentors
- Architecture Reviewers

---

# 1. Executive Summary

Aqademiq is being designed as an AI-native academic operating system rather than a traditional task management application.

The platform aims to help students:

- Organize academic work
- Prioritize important tasks
- Improve focus
- Build consistent study habits
- Reduce cognitive overload
- Receive AI-assisted planning support
- Eventually automate portions of academic workflow management

The long-term vision extends beyond productivity tracking into intelligent academic orchestration through Ada AI.

Unlike conventional productivity tools where AI is treated as an optional assistant, Ada is intended to become a primary interaction layer within the platform.

Because of this, Aqademiq requires an architecture that supports:

- Traditional CRUD workloads
- Realtime interactions
- AI-intensive workloads
- Future autonomous workflows
- Future biometric integrations
- Future analytics systems

while remaining cost-efficient and maintainable for a startup-stage engineering team.

---

# 2. Product Context

## What Aqademiq Is

Aqademiq is a student-focused academic productivity platform.

The initial product focuses on helping students manage:

- Exams
- Assignments
- Projects
- Reports
- Deadlines
- Focus sessions

while providing AI-assisted guidance through Ada AI. :contentReference[oaicite:0]{index=0}

---

## Core Product Pillars

The platform is built around five primary pillars.

### Academic Organization

Helping students organize academic responsibilities.

Examples:

- Course management
- Task management
- Deadline tracking
- Calendar integration

---

### Deep Focus

Helping students execute work effectively.

Examples:

- Focus timer
- Focus sessions
- Accountability nudges
- Haptic reminders
- Prism audio

---

### AI Assistance

Helping students make better planning decisions.

Examples:

- Onboarding assistance
- Task prioritization
- Context-aware recommendations
- Future planning automation

---

### Behavioral Systems

Helping students build sustainable habits.

Examples:

- Focus streaks
- Future analytics
- Adaptive reminders
- Productivity insights

---

### Future Academic Automation

Long-term roadmap.

Examples:

- Syllabus parsing
- Automated planning
- Workload balancing
- Predictive scheduling
- Autonomous study plans

---

# 3. Architectural Goals

The architecture exists to support business goals.

Every architectural decision should be traceable back to one or more of the following objectives.

---

## Goal 1 — Fast Product Iteration

The product is still evolving.

The architecture must support:

- rapid experimentation
- feature changes
- AI improvements
- onboarding iteration

without introducing excessive engineering overhead.

---

## Goal 2 — Independent AI Scaling

Ada AI is expected to become the most heavily utilized feature.

The architecture must allow:

- AI workloads
- embeddings
- memory retrieval
- LLM requests

to scale independently from the rest of the platform.

---

## Goal 3 — Failure Isolation

A failure in one domain should not bring down the entire application.

Examples:

If Ada fails:

- tasks should still work
- focus sessions should still work
- dashboard should still work

If analytics fails:

- user workflows should continue

---

## Goal 4 — Cost Efficiency

The company has approximately $25,000 of AWS credits available.

This enables investment in:

- infrastructure quality
- observability
- deployment maturity
- AI experimentation

However:

the architecture should still avoid wasteful infrastructure design.

---

## Goal 5 — Future Expansion

The architecture must support:

### V2

- analytics
- app blocking
- improved AI planning

### V3

- adaptive haptics
- autonomous scheduling

without requiring a complete rewrite.

---

# 4. Architectural Principles

These principles govern all future technical decisions.

---

## Principle 1 — Business Domains First

Services should be created around business capabilities.

Not around database tables.

Bad Example:

```txt
User Service
Task Service
Course Service
Profile Service
```

Good Example:

```txt
Core Platform Service
Ada AI Platform
Realtime Gateway
Worker Platform
```

Services exist because of business requirements, not because entities exist.

---

## Principle 2 — Scale What Changes

Only systems with different scaling characteristics should become independent services.

Example:

Tasks:

- CRUD heavy
- lightweight

Ada:

- compute heavy
- AI heavy

These scale differently.

Therefore they should not live together.

---

## Principle 3 — Shared Data Until Necessary

The platform will initially use:

```txt
Single PostgreSQL Cluster
Multiple Schemas
```

instead of:

```txt
Database Per Service
```

This reduces:

- complexity
- infrastructure cost
- development friction

while preserving future migration paths.

---

## Principle 4 — Async First

Expensive work should never block user requests.

Examples:

- notifications
- calendar sync
- analytics generation
- embeddings
- AI post-processing

must be executed asynchronously.

---

## Principle 5 — Realtime Only When Necessary

WebSockets are expensive.

They should only be used for:

- AI streaming
- focus synchronization
- job progress updates

Everything else should remain REST-based.

---

## Principle 6 — Managed Services Over Custom Infrastructure

If a problem is already solved reliably, buy rather than build.

Examples:

Authentication:

Use:

- Supabase Auth

or

- AWS Cognito

instead of building custom authentication.

---

# 5. Architecture Decision Records (ADR)

This section documents the reasoning behind major architectural decisions.

---

## ADR-001

### Decision

Not using a traditional monolith.

---

### Reason

The platform contains workloads with fundamentally different characteristics.

Examples:

Core Platform:

- CRUD
- database access

Ada:

- AI inference
- memory retrieval

Realtime:

- websocket connections

Workers:

- asynchronous processing

Combining these creates scaling and reliability challenges.

---

### Outcome

Rejected.

---

## ADR-002

### Decision

Not using traditional microservices.

---

### Reason

The engineering team is currently small.

Traditional microservices would introduce:

- operational complexity
- service sprawl
- duplicated infrastructure
- higher AWS costs

without providing proportional value.

---

### Outcome

Rejected.

---

## ADR-003

### Decision

Adopt Domain-Oriented Hybrid Architecture.

---

### Reason

Allows:

- selective service separation
- independent scaling
- failure isolation
- lower operational burden

while preserving future flexibility.

---

### Outcome

Accepted.

---

## ADR-004

### Decision

Shared PostgreSQL Cluster.

---

### Reason

The platform currently has tightly connected domains.

Separate databases would create:

- consistency issues
- duplicated data
- increased complexity

without significant benefits.

---

### Outcome

Accepted.

---

## ADR-005

### Decision

Separate Ada AI Platform.

---

### Reason

AI workloads:

- scale differently
- consume more resources
- evolve faster

than traditional CRUD workloads.

---

### Outcome

Accepted.

---

## ADR-006

### Decision

Separate Realtime Gateway.

---

### Reason

WebSockets require:

- long-lived connections
- different scaling models
- different resource allocation

than REST APIs.

---

### Outcome

Accepted.

---

# 6. Selected Architecture Model

## Official Architecture Pattern

Aqademiq will use:

### Domain-Oriented Hybrid Microservices

This architecture combines:

- modular monolith principles
- selective microservice extraction
- event-driven communication

into a single system.

---

## Core Philosophy

Instead of creating one service per entity:

```txt
Task Service
Course Service
Profile Service
```

multiple related domains are grouped together into a business capability.

This significantly reduces complexity while preserving scalability.

---

## Service Creation Criteria

A new service is created only if one of the following is true:

### Different Scalability Requirements

Example:

Ada AI

---

### Different Availability Requirements

Example:

Realtime Gateway

---

### Different Security Requirements

Example:

Future Device Platform

---

### Different Resource Requirements

Example:

Analytics Processing

---

### Different Deployment Cadence

Example:

Ada AI evolves faster than task management.

---

# 7. High-Level Architecture Diagram

```
                                    Users
                                      │
                                      ▼
                               CloudFront CDN
                                      │
                                      ▼
                        Application Load Balancer
                                      │
        ┌─────────────────────────────┼─────────────────────────────┐
        │                             │                             │
        ▼                             ▼                             ▼
┌─────────────────┐       ┌─────────────────┐       ┌─────────────────┐
│  Core Platform  │       │ Ada AI Platform │       │ Realtime Gateway│
│     Service     │       │                 │       │                 │
└────────┬────────┘       └────────┬────────┘       └────────┬────────┘
         │                         │                         │
         └──────────────┬──────────┴──────────┬──────────────┘
                        │                     │
                        ▼                     ▼
               ┌────────────────┐   ┌────────────────┐
               │ Redis Pub/Sub  │   │ BullMQ Queues  │
               └───────┬────────┘   └───────┬────────┘
                       └──────────┬─────────┘
                                  │
                                  ▼
                         ┌─────────────────┐
                         │ Worker Platform │
                         └────────┬────────┘
                                  │
          ┌───────────────────────┼───────────────────────┐
          │                       │                       │
          ▼                       ▼                       ▼
 ┌────────────────┐    ┌────────────────┐    ┌────────────────┐
 │   PostgreSQL   │    │    pgvector    │    │       S3       │
 └────────────────┘    └────────────────┘    └────────────────┘
```

---

# 8. Service Catalog Overview

The initial production architecture consists of four application services.

---

## Core Platform Service

Purpose:

Owns all primary academic workflows.

Examples:

- tasks
- courses
- focus sessions
- dashboard
- settings

---

## Ada AI Platform

Purpose:

Owns all AI workflows.

Examples:

- chat
- planning
- memory
- recommendations

---

## Realtime Gateway

Purpose:

Owns websocket communication.

Examples:

- AI streaming
- focus synchronization
- job updates

---

## Worker Platform

Purpose:

Owns asynchronous processing.

Examples:

- notifications
- analytics
- calendar sync
- embedding generation

---

# 9. Expected Evolution

The architecture is intentionally designed to evolve.

---

## V1

Services:

- Core Platform
- Ada AI
- Realtime Gateway
- Worker Platform

---

## V2

Additional Service Candidates:

- Analytics Platform
- App Blocking Platform

---

## V3

Additional Service Candidates:

- Device Platform
- Adaptive Haptics Platform
- Biometric Intelligence Platform

---

# Chapter 1 Summary

This chapter established:

- Product context
- Architectural goals
- Architecture principles
- Architecture decisions
- Hybrid architecture rationale
- High-level system design
- Initial service catalog

The next chapter will define each service in detail, including:

- responsibilities
- data ownership
- APIs
- communication patterns
- scaling requirements
- failure isolation strategy
- AWS resource mapping
- future evolution paths

```

```
