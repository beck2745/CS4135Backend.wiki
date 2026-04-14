# Meeting 12th 02
**Date:** 12/03/2025

**Participants:** Zoe, Maeve, Sarah, Sharon, Rebecca

**Meeting objectives:**

event storming

define project

assign initial roles

identify domain events, service boundaries, policies

# Outcomes of meeting

## Project description:
Skill Sharing Platform that connects students seeking help with tutors offering knowledge or skills

## Primary roles:
**Backend:** Sarah, Maeve, Becky

**Frontend:** Zoe, Sharon
## whimsical board for event storming
<img width="600" height="400" alt="untitled (1)" src="https://github.com/user-attachments/assets/0206fe9b-0f4a-478e-b649-762a56930f0f" />

### Outcomes from event storming
Policies defined: admin moderation action must be logged, message thread requires valid booking, booking requires valid user and valid time, booking end time reached means status change, email must contain correct characters, password must contain correct characters

**Decisions:**
messaging tied to confirmed booking

reviews only after completion

booking validates identity

admin actions logged
