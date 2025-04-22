# 🎯 MVP 1 – Core Functional Backend

## ✅ Objective

Deliver the essential backend capabilities to:
- Register and manage users (candidates and recruiters)
- Post and view job opportunities
- Enable job applications

---

## 📌 Epic: MVP 1 – Core Functional (No AI Yet)

**As a developer or recruiter, I want to use the DevJobs platform to register, search, and view job listings and candidate profiles easily and quickly.**

---

## 📋 User Stories

### DEJ-1: Project Setup
**As** a developer,  
**I want** to configure the base project using Hexagonal Architecture, Rich DDD, CI/CD, and quality tools (SonarQube, JaCoCo),  
**so that** I have a solid foundation for implementing backend functionalities.

---

### DEJ-2: TDD - Implement Register User Use Case
**As** a new user,  
**I want** to sign up with email and password,  
**so that** I can access the platform.

---

### DEJ-3: User Login/Logout
**As** a registered user,  
**I want** to login and logout securely,  
**so that** I can manage my profile.

---

### DEJ-4: Candidate Profile
**As** a candidate,  
**I want** to create and update my profile,  
**so that** recruiters can find me.

---

### DEJ-5: Job Posting
**As** a recruiter,  
**I want** to create job listings,  
**so that** I can attract suitable candidates.

---

### DEJ-6: Job Listing & Search
**As** any user,  
**I want** to browse and filter jobs,  
**so that** I can explore opportunities.

---

### DEJ-7: Job Details
**As** a candidate,  
**I want** to view job details,  
**so that** I understand if it matches my interest.

---

### DEJ-8: Job Application
**As** a candidate,  
**I want** to apply to a job with one click,  
**so that** I can express interest.

---

### DEJ-9: Recruiter Dashboard
**As** a recruiter,  
**I want** to see who applied to my jobs,  
**so that** I can follow up.

---

### DEJ-10: Backend Security (Basic)
**As** a developer,  
**I want** the system to have authentication and validation,  
**so that** the platform is secure.

---

### DEJ-11: Find User by ID
**As** a recruiter or admin,  
**I want** to find a user by their ID,  
**so that** I can retrieve specific user information.

---

### DEJ-12: Delete User Account
**As** a registered user,  
**I want** to delete my account,  
**so that** I can remove my presence from the platform if I choose to.

---

### DEJ-13: API Documentation with Swagger
**As** a developer,  
**I want** to automatically document all REST endpoints of the DevJobs platform using Swagger/OpenAPI,  
**so that** API consumers can easily explore, test, and understand the platform's capabilities.

#### Acceptance Criteria:
- [ ] The API must automatically generate documentation of routes, models, and responses.
- [ ] The documentation must be accessible visually via `/swagger-ui.html`.
- [ ] The documentation must include project information: title, description, and contact.
- [ ] The documentation must reflect error responses (400, 404, 500) with clear examples.

---

This MVP enables us to validate the product’s utility and user flows before integrating advanced AI features in the next phase.