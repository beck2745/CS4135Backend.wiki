# Project Goals

**The main goals of the project are:**

* provide secure authentication and role-based access control
* support tutor discovery through profiles, skills, and reviews
* enable users to book and manage tutoring sessions
* provide booking-linked messaging between users
* support moderation through reporting and admin features
* organise the backend using clear bounded contexts and service boundaries

**The platform supports the following user roles:**

- **Student** — searches for tutors, creates bookings, sends messages, and leaves reviews
- **Tutor** — creates a tutor profile, advertises skills, responds to bookings, and communicates with students
- **Admin** — reviews reports, moderates content, and manages blocked content and audit logs

## Core Features
* user registration and authentication
* role-based access control
* tutor profile creation and skill listing
* student profile creation
* tutor search and filtering
* booking and scheduling workflows
* messaging linked to bookings
* tutor reviews and ratings
* reporting and moderation features

## Functional Scope

The system supports:

* user sign-up and login
* profile retrieval and update
* tutor profile management
* skill-based tutor discovery
* booking creation and status updates
* booking-linked messaging threads
* review submission
* moderation actions on reported content

## Non-Functional Requirements

**The architecture is designed to support:**

* separation of concerns
* maintainability
* clear data ownership
* secure access to protected endpoints

## System Summary

The final backend is implemented as a set of Spring Boot microservices organised around bounded contexts. These services are supported by other platform services including an API Gateway, Discovery Service, and Config Service. The frontend is implemented as a React single-page application built with Vite.