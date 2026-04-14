# Skill Sharing Platform - Project Wiki

## Welcome

This Wiki serves as the central documentation repository for the **CS4135 Software Architectures Project** - a Skill Sharing Platform that connects students seeking help with tutors offering knowledge or skills.

## Project Overview

**Problem Statement:**
- Students struggle to find reliable and convenient help for specific subjects or skills. Current solutions lack structured scheduling, secure communication, and reliable feedback mechanisms.

**Implemented Solution:**
- The project delivers a web-based skill sharing platform that supports both students and tutors within a single system. Users can register and authenticate, manage tutoring bookings, communicate through booking-linked messaging, explore tutor profiles and skills, leave reviews, and use administrative reporting and moderation features. The final system is implemented using a microservice architecture, with business capabilities separated into independent services aligned to bounded contexts. Platform-level services such as an API Gateway, Discovery Service, and Config Service support routing, service registration, and centralised configuration.

**Core System Features:**
- Secure user authentication with role-based access control
- Tutor profiles with skills, ratings, and review support
- Booking and scheduling workflows for tutoring sessions
- Messaging linked to bookings
- Reporting and moderation features for administrative oversight
- Tutor discovery through profiles, skills, and reviews

## Quick Navigation

- [Project Documentation](Project-Documentation)
- [Architecture Design](Architecture-Design)
- [API Documentation](API-Documentation)
- [Database Schema](Database-Schema)
- [Development Guidelines](Development-Guidelines)
- [Sprint Planning](Sprint-Planning)
- [Team Contributions](Team-Contributions)
- [Meeting Notes](Team-Contributions)



* [Meeting 12th/2](Meeting-12th-02)

* [Meeting 18th/2](Meeting-18th-02)

* [Meeting 11th/3](Meeting-11th-03)

* [Meeting 06/4](Meeting-06th-04)

## Team Members

| Name | Student ID | Primary Role |
|------|-----------|--------------|
| **Zoe Dunworth** | 22338594 | Backend Development - Booking & Scheduling |
| **Maeve Bray** | 22347544 | Backend Development - Admin Features |
| **Rebecca Meade** | 22357564 | Backend Development - Identity & Access |
| **Sharon Akachi-Kanu** | 22360247 | Frontend Development - Messaging System |
| **Sarah Kelly** | 22340793 | Frontend Development - Tutor Profiles & Filtering |

## Repository Links

- **Frontend (React):** [CS4135SkillProject-R](https://github.com/Maeve-Bray/CS4135GroupProjectFrontEnd)
- **Backend (Spring Boot):** [CS4135Skillsbackend](https://github.com/beck2745/CS4135Backend)

## Technology Stack

**Frontend:**
- React 18
- Redux Toolkit (state management)
- React Router (routing)
- Axios (API calls)

**Backend:**
* Spring Boot
* Spring Security with JWT
* Spring Data JPA
* H2 / PostgreSQL
* Spring Cloud Gateway
* Eureka Service Discovery
* Spring Cloud Config

## Project Status

🟢 **In Progress** - Project Setup Phase Complete

**Last Updated:** February 2026

---

*The team actively maintains this Wiki throughout the development lifecycle.*