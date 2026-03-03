#  Project Documentation

#  CampusHire – Smart Campus Recruitment Platform

---

##  Problem Statement

Many colleges lack a centralized and intelligent system to manage campus recruitment efficiently.  
Students struggle to track opportunities, companies face difficulty filtering candidates, and there is no automated system to match resumes with job requirements.

**CampusHire** aims to solve this problem by providing a centralized recruitment platform with AI-based resume-job matching.

---

##  Target Users

###  Student
- Create and manage profile
- Upload resume
- View job opportunities
- Apply for jobs
- View match score

###  Company
- Register company account
- Post job openings
- View applicants
- Shortlist candidates

###  Admin
- Manage users
- Monitor job postings
- View platform statistics

---

##  Core Features (MVP)

###  1. Authentication System
- User Registration
- User Login
- Role-Based Access (Student / Company / Admin)
- JWT-based secure authentication

###  2. Student Profile Management
- Add skills
- Upload resume
- Edit profile

###  3. Job Management
- Post job
- Edit job
- Delete job
- View job listings

###  4. Job Application System
- Apply to job
- Store application details
- Track application status

###  5. AI Resume Matching
- Extract skills from resume
- Compare with job required skills
- Generate match score (%)

###  6. Dashboard
- Student: Applied jobs list
- Company: Applicants list
- Admin: Platform analytics

---

##  System Architecture
Frontend (React)
↓
Backend API (Node.js + Express)
↓
Database (MongoDB Atlas)

AI Microservice (Python Flask)
---

##  Technology Stack

### 🔹 Frontend
- React.js
- Axios
- Tailwind CSS

### 🔹 Backend
- Node.js
- Express.js
- JWT Authentication

### 🔹 Database
- MongoDB Atlas
- Mongoose ODM

### 🔹 AI Service
- Python
- Flask API
- Basic NLP / Keyword Matching

### 🔹 Deployment
- Frontend → Vercel
- Backend → Render
- Database → MongoDB Atlas

---

##  Software Development Lifecycle (SDLC)

This project follows a structured development approach:

1. Requirement Analysis  
2. System Design  
3. Backend Development  
4. Frontend Integration  
5. AI Integration  
6. Testing  
7. Deployment  
8. Maintenance  

---

##  Project Objective

To build a scalable, secure, and intelligent recruitment platform that demonstrates:

- Full Stack Development
- REST API Design
- Authentication & Authorization
- Database Schema Design
- AI Integration
- Cloud Deployment

---

##  Future Enhancements

- Advanced AI skill extraction
- Email notifications
- Real-time chat between recruiter & student
- Interview scheduling system
- Analytics dashboard with graphs

---

##  Author

Meghana  
B.Tech Student | Aspiring Software Engineer  
