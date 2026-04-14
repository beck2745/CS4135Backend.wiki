## Schema Overview

The system follows a microservice architecture in which each service owns its own persistence. Rather than using one shared database schema, each service maintains data relevant to its own bounded context.

## Identity Service Data Model

Main entities:

* User 
* Supporting enums such as UserRole and AccountState

Stores:

* user ID
* name
* email
* password hash
* assigned role
* account state

## Booking Service Data Model

Main entities:

* Booking
* StudentProfile
* Supporting enum BookingStatus

Stores:

* booking ids
* student and tutor ids
* session timing
* skill
* notes
* booking status
* supporting student profile details

## Messaging Service Data Model

Main entities:

* MessageThread
* Message

Stores:

* thread identifiers
* booking identifiers
* sender identifiers
* message content
* timestamps

A one-to-many relationship exists between message threads and messages.

## Tutor Service Data Model

Main entities:

* TutorProfile
* TutorSkill
* TutorReview

Stores:

* tutor profile details
* associated user ID
* biography
* rating information
* skill lists
* review data

A tutor profile may have many skills and many reviews.

## Admin Service Data Model

Main entities:

* Report
* BlockedContent
* AdminActionLog
* supporting enums such as ReportStatus, ContentType, and AdminActionType

Stores:

* reported content identifiers
* reporting user IDs
* moderation reasons
* blocked content records
* admin action history
* Cross-Service Identifiers

Cross-service relationships are represented through identifiers rather than shared foreign keys across service boundaries. 

For example:

* bookings store student and tutor IDs
* message threads store booking IDs
* tutor reviews store booking IDs and user IDs
* reports store content identifiers and reporting user IDs

## Persistence Ownership Notes

Each service owns its own data and manages its own repositories. Cross-context information is accessed through APIs rather than direct database sharing.