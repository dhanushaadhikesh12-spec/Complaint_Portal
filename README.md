# Complaint_Portal
# Campus Complaint & Compliance Portal

A full-stack institutional issue-tracking, resolution, SLA-monitoring, and compliance management system built with **Spring Boot 3**, **Java 21**, **MySQL**, and **React (Vite)**. It connects **Students**, **Complaint Handlers**, **Department Admins**, and **Super Admins** through role-tailored portals and a unified JWT-secured REST API.

---

## Key Features

- **Role-Based Access Control (RBAC):** Stateless JWT (`HMAC-SHA256`) authentication and BCrypt password hashing across four roles: `SUPER_ADMIN`, `DEPARTMENT_ADMIN`, `COMPLAINT_HANDLER`, and `STUDENT`.
- **Unified & Dedicated Portals:**
  - `frontend/` — Main React portal supporting both Staff/Admin routes (`/dashboard`, `/complaints`, `/students`, `/audit`, `/admin-users`, `/settings`) and Student routes (`/student/*`).
  - `frontend-student/` — Standalone Student Portal app.
- **Automated Category Routing:** Automatically maps incoming complaints across categories (`ACADEMIC`, `INFRASTRUCTURE`, `HOSTEL`, `TRANSPORT`, `CANTEEN`, `IT`, `MAINTENANCE`, `SAFETY`, `FACILITY`, `OTHER`) to institutional departments.
- **Complaint Lifecycle State Machine:** Enforces valid transitions across `NEW` → `VALIDATING` → `ASSIGNED` → `IN_PROGRESS` → `RESOLVED` → `STUDENT_VERIFICATION` → `CLOSED` / `REOPENED`, as well as `ESCALATED` and `REJECTED`.
- **Priority SLA Engine:** Automatic due-date calculation and scheduled breach monitoring (`@EnableScheduling`):
  - `CRITICAL`: 4 hours
  - `HIGH`: 24 hours
  - `MEDIUM`: 72 hours
  - `LOW`: 168 hours (7 days)
- **Evidence Attachments:** Multipart file upload and authenticated streaming (`15MB` max file size, `50MB` max request size).
- **Collaboration & Accountability:** Public and internal staff-only comments, escalation tracking, student verification & feedback ratings, in-app notifications (`notifications` & `student_notifications`), status history, and immutable audit logs.
- **Analytics Dashboard:** Status, category, priority, department breakdowns, and SLA compliance metrics powered by Recharts.

---

## Tech Stack

- **Backend (`backend/`):** Java 21, Spring Boot 3.3.5 (Web, Data JPA, Security, Validation), JJWT 0.12.6, Lombok, MySQL Connector/J, Maven
- **Database (`database/`):** MySQL 8+ (`InnoDB`, `utf8mb4`)
- **Admin & Unified Frontend (`frontend/`):** React 18, Vite 5, React Router 6, Axios, Recharts, Lucide React, React Hot Toast
- **Standalone Student Frontend (`frontend-student/`):** React 18, Vite 5, React Router 6, Axios, Lucide React, React Hot Toast

---

## Project Structure

```text
Complaint_Portal/
├── backend/                     # Spring Boot 3 REST API (Maven + Dockerfile)
│   ├── Dockerfile
│   ├── pom.xml
│   ├── .env.example
│   └── src/main/
│       ├── java/com/campus/complaint/
│       │   ├── config/          # DataSeeder, SecurityConfig
│       │   ├── controller/      # Auth, Complaint, Dashboard, Role Portals, Attachments, Audit, Notifications
│       │   ├── dto/             # Request & Response DTOs
│       │   ├── entity/          # JPA entities & lifecycle enums
│       │   ├── exception/       # GlobalExceptionHandler & custom exceptions
│       │   ├── repository/      # Spring Data JPA repositories
│       │   ├── security/        # JwtTokenProvider, JwtAuthenticationFilter, CustomUserDetailsService
│       │   └── service/         # Business logic, SLA checks, audit & notification services
│       └── resources/
│           └── application.yml
├── frontend/                    # Unified Admin + Student React Portal (Vite, port 3000)
│   ├── .env.example
│   ├── vercel.json
│   ├── vite.config.js
│   └── src/
├── frontend-student/            # Standalone Student React Portal (Vite, port 5174)
│   ├── .env.example
│   ├── vite.config.js
│   └── src/
├── database/
│   ├── schema.sql               # 12-table MySQL schema
│   ├── seed_data.sql            # SQL seed script
│   └── full_dump.sql            # Full database dump
├── uploads/                     # Evidence upload storage directory
├── test_evidence_flow.py        # End-to-end Python test for evidence upload & access control
├── PROJECT_HANDOFF.md           # Detailed system architecture & API documentation
└── PROJECT_FILE_MAP.md          # Fast-lookup file index
```

---

## Prerequisites

- **Java 21** (JDK 21) and **Maven 3.9+**
- **MySQL 8.0+** (local or cloud MySQL such as Aiven)
- **Node.js 18+** and **npm**
- **Docker** (optional, for containerized backend deployment)
- **Python 3** (optional, for running `test_evidence_flow.py`)

---

## Getting Started

### 1. Database Setup

You can let Spring Boot auto-create tables (`spring.jpa.hibernate.ddl-auto=update`) and seed initial data via `DataSeeder` on startup, **or** initialize the database manually using the SQL scripts:

```bash
mysql -u root -p -e "CREATE DATABASE IF NOT EXISTS campus_complaint_portal;"
mysql -u root -p campus_complaint_portal < database/schema.sql
# Optional: load SQL seed data
mysql -u root -p campus_complaint_portal < database/seed_data.sql
```

### 2. Backend Setup (`backend/`)

Configure environment variables (see `backend/.env.example`):

| Variable | Description | Default / Example |
| :--- | :--- | :--- |
| `PORT` | Server port | `8080` |
| `DB_URL` | MySQL JDBC connection string | `jdbc:mysql://localhost:3306/campus_complaint_portal?createDatabaseIfNotExist=true&useSSL=false&serverTimezone=UTC&allowPublicKeyRetrieval=true` |
| `DB_USERNAME` | MySQL username | `root` |
| `DB_PASSWORD` | MySQL password | `<your-mysql-password>` |
| `JWT_SECRET` | Base64-encoded HMAC-SHA256 secret (256-bit+) | `<your-base64-jwt-secret>` |

Run the backend with Maven:

```bash
cd backend
cp .env.example .env
# Edit .env with your database credentials and JWT secret
mvn spring-boot:run
```

The API will start on `http://localhost:8080` (`GET /api/health` for health checks).

#### Running Backend via Docker

```bash
cd backend
docker build -t campus-complaint-backend .
docker run -p 8080:8080 \
  -e PORT=8080 \
  -e DB_URL="<your-jdbc-url>" \
  -e DB_USERNAME="<your-db-user>" \
  -e DB_PASSWORD="<your-db-password>" \
  -e JWT_SECRET="<your-base64-jwt-secret>" \
  campus-complaint-backend
```

### 3. Unified Frontend Setup (`frontend/`)

```bash
cd frontend
cp .env.example .env
npm install
npm run dev
```

By default, `frontend/` runs at `http://localhost:3000` (configured in `frontend/vite.config.js`) and proxies `/api` requests to `http://localhost:8080`.

Environment variables (`frontend/.env.example`):

```env
VITE_API_BASE_URL=http://localhost:8080/api
VITE_API_ORIGIN=http://localhost:8080
```

### 4. Standalone Student Portal Setup (`frontend-student/`)

```bash
cd frontend-student
cp .env.example .env
npm install
npm run dev
```

By default, `frontend-student/` runs at `http://localhost:5174` and proxies `/api` requests to `http://localhost:8080`.

---

## Demo Accounts (Seeded by `DataSeeder`)

On first startup with empty tables, `DataSeeder` seeds **7 departments**, **7 admin/handler accounts**, **15 students**, and sample complaints:

| Role | Username / ID | Password | Scope |
| :--- | :--- | :--- | :--- |
| `SUPER_ADMIN` | `superadmin` | `Admin@123` | Full system access |
| `DEPARTMENT_ADMIN` | `itadmin` | `Admin@123` | Information Technology (`IT`) |
| `DEPARTMENT_ADMIN` | `hosteladmin` | `Admin@123` | Hostel Administration (`HOSTEL`) |
| `COMPLAINT_HANDLER` | `handler1` – `handler4` | `Handler@123` | Assigned complaints (`IT`, `HOSTEL`, `FACILITIES`, `ACADEMIC`) |
| `STUDENT` | `STU001` – `STU015` | `Student@123` | Student self-service portal |

> **Security Note:** Change default seeded passwords and override `JWT_SECRET` and `DB_PASSWORD` before deploying to production.

---

## API Overview

| Base Route | Role / Access | Purpose |
| :--- | :--- | :--- |
| `/api/auth` | Public / Authenticated | Login, student registration, `/me`, health |
| `/api/health` | Public (`GET`, `HEAD`) | Service health check |
| `/api/complaints` | Authenticated | Complaint CRUD, filtering, assignment, status, priority, comments, escalations, resolve/close, attachments |
| `/api/dashboard`, `/api/reports` | Authenticated (`reports`: `SUPER_ADMIN`, `DEPARTMENT_ADMIN`) | Aggregated dashboard metrics and reports |
| `/api/student` | `STUDENT` | Student dashboard, complaint intake, attachments, verification (`CLOSED`/`REOPENED`), comments, profile |
| `/api/department` | `DEPARTMENT_ADMIN` | Department-scoped complaints, handler assignment, escalations, reports |
| `/api/handler` | `COMPLAINT_HANDLER` | Assigned complaint queue, status updates, resolution, profile |
| `/api/admin` | `SUPER_ADMIN` | Executive overview, escalations, reports, audit logs, users, departments |
| `/api/admin-mgmt` | `SUPER_ADMIN` | Staff/admin user creation, activation toggle, deletion, departments |
| `/api/audit-logs` | `SUPER_ADMIN` | Paginated system audit trail |
| `/api/notifications` | Staff Authenticated | In-app notification listing, unread count, mark read |

---

## Verification & Testing

With the backend running on `http://localhost:8080` and seeded data present, you can verify end-to-end evidence upload and attachment authorization using the included Python script:

```bash
python3 test_evidence_flow.py
```

---

## Deployment Notes

- **Backend:** Deployable as a container using `backend/Dockerfile` (multi-stage Maven + Eclipse Temurin 21 JRE Alpine image).
- **Frontend:** Ready for static hosting on Vercel/Netlify (`frontend/vercel.json` and `frontend/public/_redirects` handle SPA client-side routing). Set `VITE_API_BASE_URL` and `VITE_API_ORIGIN` to your deployed backend URL.

---

## Additional Documentation

- [`PROJECT_HANDOFF.md`](PROJECT_HANDOFF.md) — Deep-dive technical handoff, data flows, state transitions, and full API reference.
- [`PROJECT_FILE_MAP.md`](PROJECT_FILE_MAP.md) — Compact file-by-file responsibility index.
