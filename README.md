"# Nexus Hub

Nexus Hub is a role-based student information and learning management portal.

## Architecture

- **Frontend:** React 18, Vite, React Router, and Tailwind CSS. The UI includes student, faculty, administrator, and LMS pages. Its API base URL is `VITE_API_URL`, defaulting to `http://localhost:5000`.
- **Backend:** Java 17, Spring Boot 3, Spring Web, Spring Security, JWT authentication, and Spring Data JPA.
- **Database:** MySQL 8. The backend maps entities for users, students, faculty, courses, enrollments, subjects, assignments, attendance, marks, notifications, audit logs, time slots, and system topology. Hibernate updates the schema on startup.
- **API:** Authentication is under `/api/auth`; dashboard data is under `/api/dashboard`; LMS endpoints are under `/api/lms`; administrator endpoints are under `/api/admin`.

Some dashboard responses are currently hard-coded demo data. The backend's startup seeder inserts one demo account per role and sample records; it is intended for local development, not production.

## Local setup

### Requirements

- MySQL Server 8, running on `localhost:3306`
- Java 17 and Maven
- Node.js and npm

The local database `nexus_erp` can be created in MySQL Workbench or with:

```sql
CREATE DATABASE IF NOT EXISTS nexus_erp
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_0900_ai_ci;
```

In PowerShell, set the MySQL password and a fresh JWT signing key in the terminal where you will run the backend. These values are not stored in the repository:

```powershell
$env:SPRING_DATASOURCE_USERNAME = "root"
$env:SPRING_DATASOURCE_PASSWORD = Read-Host "Local MySQL password"
$secretBytes = New-Object byte[] 32
$rng = [Security.Cryptography.RandomNumberGenerator]::Create()
$rng.GetBytes($secretBytes)
$env:APP_JWT_SECRET = [Convert]::ToBase64String($secretBytes)
$rng.Dispose()
```

Start the backend from the `Backend` directory. Hibernate creates or updates the application's tables in `nexus_erp` at startup.

```powershell
cd Backend
mvn spring-boot:run
```

In a second terminal, start the frontend:

```powershell
cd Frontend
npm ci
npm run dev
```

Open the local URL printed by Vite. To point the frontend at another backend, set `VITE_API_URL` before starting Vite.

## Local demo accounts

The backend startup seeder ensures these three local development accounts exist:

| Role | Username | Password |
|---|---|---|
| Admin | `admin` | `admin123` |
| Faculty | `faculty1` | `password123` |
| Student | `student1` | `password123` |

These are public demo credentials. Do not use them in production.

## Configuration

The backend defaults to the local `nexus_erp` database. Override `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME`, and `SPRING_DATASOURCE_PASSWORD` for another MySQL instance. Set `APP_JWT_SECRET` to a private, randomly generated key; never commit database credentials or signing keys.

Environment files (including `Frontend/.env.production`) and Maven build output are excluded from Git."
