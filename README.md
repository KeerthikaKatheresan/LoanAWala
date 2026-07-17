# Loan Management System

A full-stack loan management application built during my internship at Mphasis, allowing users to apply for loans, track repayments, view schedules, and manage their profile — with an action history/audit trail.

## Tech Stack

**Frontend:** React.js, React Router, Chart.js, Ant Design, Bootstrap, Axios, jsPDF
**Backend:** Java, Spring Boot, Spring Security (JWT-based auth), Spring Data JPA
**Database:** MySQL

## Features

- **Authentication** — JWT-based login/signup with password strength validation (zxcvbn)
- **Loan Management** — apply for loans, view loan details, track pending/approved status
- **Repayment Tracking** — calculate repayments, view repayment history and schedules
- **Dashboard & Analytics** — visual charts of loan/repayment data (Chart.js)
- **Notifications** — scheduled reminders for upcoming/due repayments (Spring `@Scheduled`)
- **Action History / Audit Log** — tracks user actions for accountability
- **PDF Export** — downloadable loan and repayment records (jsPDF)
- **Protected Routes** — role-based route guarding on the frontend

## Project Structure

```
LoanManagementSystem/
├── frontend/
│   └── src/
│       ├── components/     # Page & feature components (Dashboard, Login, Signup, LoanDetails, etc.)
│       ├── styles/          # Component-level CSS
│       ├── App.jsx
│       └── main.jsx
└── backend/
    └── src/main/java/com/example/sample_project/
        ├── controller/       # REST controllers (Auth, Loan, Repayment, Notification, User, Action)
        ├── service/          # Business logic layer
        ├── repository/       # Spring Data JPA repositories
        ├── entity/           # JPA entities (Loan, Users, Repayment, Notification, Actions)
        ├── dto/              # Request/response DTOs
        ├── security/         # JWT filter & utility classes
        ├── config/           # Web/CORS configuration
        ├── scheduler/        # Scheduled notification jobs
        └── action/           # Action/audit recording
        (+ corresponding unit tests under src/test/java)
```

## Running Locally

**Backend**
```bash
cd backend
# configure your MySQL connection in src/main/resources/application.properties
mvn spring-boot:run
```

**Frontend**
```bash
cd frontend
npm install
npm run dev
```

## Notes

This is a personal reconstruction of the project I built during my Mphasis internship (Jan–May 2025), rebuilt from my own project documentation to showcase the architecture and code — no proprietary company data or credentials are included.
