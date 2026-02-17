## Authentication Endpoints

### POST /api/auth/register
**Description:** Register a new user
**Request Body:**
\`\`\`json
{
  "username": "string",
  "email": "string",
  "password": "string",
  "role": "STUDENT | TUTOR"
}
\`\`\`

### POST /api/auth/login
**Description:** Login and receive JWT token
**Response:**
\`\`\`json
{
  "token": "jwt-token-here",
  "user": {...}
}
\`\`\`

## Tutor Endpoints

### GET /api/tutors
**Description:** Get all available tutors
**Auth Required:** Yes
**Response:** Array of tutor objects

### GET /api/tutors/{id}
**Description:** Get specific tutor details

## Appointment Endpoints
...
