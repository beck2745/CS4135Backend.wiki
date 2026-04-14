## Architectural Overview

SkillSwap is implemented using a microservice architecture. The system is divided into a set of independently deployable backend services aligned to bounded contexts, supported by platform services for routing, service registration, and centralised configuration. The frontend is implemented as a React single-page application and communicates with the backend through the API Gateway.

## Architectural Style Chosen

The system uses a microservice architecture. This style was chosen to support clear ownership of domain logic, independent evolution of features, and stronger alignment with Domain-Driven Design principles.

## Frontend Architecture

The frontend is implemented as a React single-page application using Vite. It provides the user-facing interface for authentication, tutor browsing, bookings, messaging, reviews, and administration. In the integrated architecture, the frontend communicates with the backend exclusively through the API Gateway.

## Services

**The microservice architecture is supported by three platform-level services:**

* API Gateway — acts as the single entry point for frontend requests and routes them to the correct microservice
* Discovery Service — supports service registration and lookup across the system
* Config Service — provides centralised external configuration to the gateway and backend services

**The five core microservices are:**

* Identity & Access Service — authentication, JWT issuance, user roles, and account state
* Booking & Scheduling Service — booking lifecycle, scheduling, and student profile support
* Messaging Service — threads and messages linked to bookings
* Tutor Profile & Matching Service — tutor profiles, skills, reviews, and tutor discovery
* Admin Features Service — reports, blocked content, moderation, and audit logging

The service boundaries are aligned with bounded contexts identified through DDD analysis. Each service owns its own business logic and persistence within its context. Cross-context communication is handled through APIs and identifiers rather than direct sharing of domain models.

## Inter-Service Communication

Services interact through controlled service-to-service communication where needed. Examples include:

* booking validation against identity information
* booking-linked messaging
* tutor review validation against bookings
* admin moderation access to user or message-related information

## Maintainability

The architecture supports maintainability through separation of concerns and service-level responsibility. It also improves scalability by allowing individual services to evolve or be deployed independently as system requirements grow.