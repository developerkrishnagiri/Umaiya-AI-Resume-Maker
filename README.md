# Umaiya AI Resume Maker

An AI-powered career platform and resume builder built with **Spring Boot** and **React + Vite**, featuring resume creation, ATS scoring, job matching, cover letter generation, interview preparation, a job portal, and recruiter/admin workflows.

---

## Features

### Job Seeker
- **Resume Builder & Import/Export:** Create, edit, and organize resumes (`Experience`, `Education`, `Skill`, `Project`, `Certification`, `Language`), import existing PDF/DOCX resumes (`Apache PDFBox` / `Apache POI`), and export to PDF (`html2pdf.js`, `jsPDF`, `html2canvas`).
- **ATS Checker & JD Match:** Analyze resumes for ATS compatibility, match against job descriptions, and generate tailored cover letters.
- **Job Portal:** Browse and search jobs, save listings, apply to roles, and track application status.
- **Interview Prep & Mock Interviews:** Practice role-specific interview questions and AI-driven mock interview sessions.
- **Career Analytics & Account Management:** View career analytics and manage subscriptions.

### Recruiter & Admin
- **Recruiter Dashboard:** Post and manage job listings and review job candidates (`/recruiter`).
- **Admin Dashboard:** Manage users, moderate job listings, and view platform analytics (`/admin`).

### Platform & Security
- **Authentication:** Email/password registration and login with JWT access & refresh tokens, email verification, password reset, and OAuth2 login (Google & LinkedIn).
- **AI Integrations:** OpenAI and Google Gemini services (`OpenAiService`, `GeminiService`).
- **Payments & Storage:** Stripe subscription checkout/webhooks and optional AWS S3 integration.

---

## Tech Stack

- **Backend:** Java 21, Spring Boot 3.2.3 (Web, Data JPA, Security, Validation, Mail, OAuth2 Client, Actuator), Flyway, PostgreSQL, Lombok, JJWT 0.12.5, OkHttp, Apache PDFBox 3.0.1, Apache POI 5.2.5, Stripe Java SDK.
- **Frontend:** React 18, Vite 5, Tailwind CSS 3, React Router 6, Zustand, Axios, React Hook Form, Recharts, Lucide React, dnd-kit.
- **Database & Infrastructure:** PostgreSQL 16+ (H2 in-memory profile `local` also configured for testing), Docker & Docker Compose, Nginx, Render (`render.yaml`).

---

## Project Structure

```text
Umaiya-AI-Resume-Maker/
├── backend/
│   ├── src/main/java/com/aicareer/
│   │   ├── config/          # Security & app configuration
│   │   ├── controller/      # REST API controllers (Auth, Resume, ATS, Job, Interview, Subscription, Admin)
│   │   ├── dto/             # Request/response DTOs
│   │   ├── entity/          # JPA entities
│   │   ├── enums/           # Domain enums
│   │   ├── exception/       # Global exception handling
│   │   ├── repository/      # Spring Data JPA repositories
│   │   ├── security/        # JWT filter & security helpers
│   │   └── service/         # Business logic & AI/email/import services
│   ├── src/main/resources/
│   │   ├── application.yml
│   │   ├── application-local.yml
│   │   ├── application-prod.yml
│   │   └── db/migration/    # Flyway SQL migrations (V1, V2)
│   ├── Dockerfile
│   └── pom.xml
├── frontend/
│   ├── src/
│   │   ├── api/             # Axios API client (/api)
│   │   ├── components/      # Shared UI & layouts (Dashboard, Recruiter, Admin)
│   │   ├── pages/           # Auth, Resume, ATS, Jobs, Interview, Recruiter, Admin pages
│   │   └── store/           # Zustand auth store
│   ├── Dockerfile
│   ├── nginx.conf
│   ├── package.json
│   └── vite.config.js       # Proxies /api, /oauth2, /login/oauth2 -> http://localhost:8080
├── docker-compose.yml
└── render.yaml
```

---

## Prerequisites

- **Java:** JDK 21
- **Maven:** Apache Maven 3.9+
- **Node.js:** v18+ (tested with v22) and `npm`
- **PostgreSQL:** PostgreSQL 16+ (or Docker Desktop if running via Docker Compose)

---

## Running Locally

### 1. Start PostgreSQL
Ensure a PostgreSQL database exists (for example, `ai_career_platform` on `localhost:5432`). Flyway will automatically run the migrations in `backend/src/main/resources/db/migration` on startup.

### 2. Run the Backend (Port `8080`)
From the repository root, pass your local database connection details (overriding the defaults in `application.yml`):

```powershell
mvn -f backend/pom.xml spring-boot:run "-Dspring-boot.run.arguments=--spring.datasource.url=jdbc:postgresql://localhost:5432/ai_career_platform --spring.datasource.username=postgres --spring.datasource.password=<your-db-password>"
```

Or via environment variables (`DB_URL`, `DB_USERNAME`, `DB_PASSWORD`):

```powershell
$env:DB_URL="jdbc:postgresql://localhost:5432/ai_career_platform"
$env:DB_USERNAME="postgres"
$env:DB_PASSWORD="<your-db-password>"
mvn -f backend/pom.xml spring-boot:run
```

### 3. Run the Frontend (Port `5173`)
In a separate terminal:

```powershell
cd frontend
npm install
npm run dev
```

Open **http://localhost:5173/** in your browser. Vite proxies `/api`, `/oauth2`, and `/login/oauth2` requests to `http://localhost:8080`.

---

## Running with Docker Compose

You can also start PostgreSQL, the backend, and the frontend together:

```powershell
docker compose up --build
```

- Frontend: `http://localhost:5173`
- Backend: `http://localhost:8080`
- PostgreSQL: `localhost:5432` (`ai_career_platform`)

---

## Environment Variables

Key configuration variables read by `backend/src/main/resources/application.yml`:

| Variable | Description |
| --- | --- |
| `PORT` | Backend server port (default `8080`) |
| `DB_URL` | PostgreSQL JDBC connection URL (`jdbc:postgresql://...`) |
| `DB_USERNAME` | PostgreSQL username |
| `DB_PASSWORD` | PostgreSQL password |
| `JWT_SECRET` | Secret key used to sign JWT tokens |
| `FRONTEND_URL` | Frontend base URL (default `http://localhost:5173`) |
| `OPENAI_API_KEY` / `OPENAI_MODEL` / `OPENAI_BASE_URL` | OpenAI API credentials, model (default `gpt-4o-mini`), and base URL |
| `DEEPSEEK_API_KEY` / `DEEPSEEK_MODEL` / `DEEPSEEK_BASE_URL` | DeepSeek OpenAI-compatible credentials, model (default `deepseek-flash`), and base URL |
| `OPENROUTER_API_KEY` / `OPENROUTER_MODEL` / `OPENROUTER_BASE_URL` | OpenRouter OpenAI-compatible credentials, model (default `openrouter/free`), and base URL |
| `GEMINI_API_KEY` / `GEMINI_MODEL` | Google Gemini API credentials & model |
| `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET` | Google OAuth2 credentials |
| `LINKEDIN_CLIENT_ID` / `LINKEDIN_CLIENT_SECRET` | LinkedIn OAuth2 credentials |
| `MAIL_HOST` / `MAIL_PORT` / `MAIL_USERNAME` / `MAIL_PASSWORD` | SMTP settings for verification & password reset emails |
| `STRIPE_SECRET_KEY` / `STRIPE_WEBHOOK_SECRET` | Stripe billing & webhook configuration |
| `AWS_ACCESS_KEY` / `AWS_SECRET_KEY` / `AWS_REGION` / `AWS_BUCKET` | Optional AWS S3 storage configuration |
