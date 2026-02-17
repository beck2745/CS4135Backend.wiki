 

## Entity Relationship Diagram
[Insert ERD image]

## Tables

### Users
| Column | Type | Constraints |
|--------|------|-------------|
| id | BIGINT | Primary Key, Auto-increment |
| username | VARCHAR(50) | NOT NULL, UNIQUE |
| email | VARCHAR(100) | NOT NULL, UNIQUE |
| password | VARCHAR(255) | NOT NULL (hashed) |
| role | ENUM | STUDENT, TUTOR, ADMIN |

### Tutors
| Column | Type | Constraints |
|--------|------|-------------|
| id | BIGINT | Primary Key |
| user_id | BIGINT | Foreign Key (Users) |
| bio | TEXT | |
| skills | JSON/TEXT | |

### Appointments
...
