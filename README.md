# DocQuery AI — Secure Company Knowledge Assistant

**Team 13**

DocQuery AI is a company knowledge assistant that helps employees find information in uploaded documents. It includes secure authentication, role-based access, document permissions, question-and-answer functionality, and query history.

## Live Demo

- **Frontend (Live App):** https://docquery-ai-1-ch5r.onrender.com/
- **Backend (API):** https://docquery-ai-b5de.onrender.com/

Open the frontend link to use the application. The backend link is for the API; its root URL may not display a web page.

## Project Structure

```text
DocQuery-AI/
├── backend/    # Spring Boot backend and MySQL integration
└── frontend/   # React and Vite frontend
```

## Features

- Employee registration and login using JWT authentication
- Role-based access for employees and administrators
- Document upload and permissions
- Ask questions about uploaded documents
- View previous question-and-answer history
- Admin dashboard for administrative tasks
- Optional AI-written answers using the OpenAI API

## Technology Stack

| Component | Technologies |
|---|---|
| Frontend | React, Vite |
| Backend | Java 17+, Spring Boot |
| Database | MySQL 8 |
| Authentication | JWT |
| Build tools | Maven, npm |
| Local database setup | Docker Compose or local MySQL |

## Requirements

Install the following before running the project locally:

- Java 17 or later
- Maven 3.9 or later
- Node.js 18 or later
- Docker Desktop **or** MySQL 8

The database must be named `docquery_ai`.

## Run Locally

### 1. Start MySQL

From the project root, start the MySQL container:

```bash
cd backend
docker compose up -d
```

If you use a local MySQL installation instead, make sure the `docquery_ai` database exists and configure the database credentials in the backend settings.

### 2. Start the backend

Open a terminal in the project root:

```bash
cd backend
mvn spring-boot:run
```

Wait until the terminal displays:

```text
Started DocQueryApplication
```

### 3. Start the frontend

Open a **second terminal** in the project root:

```bash
cd frontend
npm install
npm run dev
```

Open the frontend in your browser:

- **Frontend:** http://localhost:5173
- **Backend:** http://localhost:8080

Keep the frontend on port `5173` for local development because the backend CORS configuration allows that origin.

## Create the First Administrator

Public signup creates an employee account. To make an account an administrator:

1. Register through the application.
2. Open MySQL and run the following query, replacing the example email with the registered account’s email:

```sql
USE docquery_ai;

UPDATE app_users
SET role = 'ADMIN'
WHERE email = 'your-email@example.com';
```

With Docker, you can run the update from a terminal:

```bash
docker exec -it docquery-mysql mysql -uroot -proot docquery_ai \
  -e "UPDATE app_users SET role='ADMIN' WHERE email='your-email@example.com';"
```

Log out and log in again to receive the administrator role.

## Optional: AI-Written Answers

DocQuery AI can use an OpenAI API key to generate written answers. Without the key, answers show matching excerpts from the documents.

Set `OPENAI_API_KEY` using the instructions in `backend/.env.example` before starting the backend.

Keep API keys and database passwords private. Do not commit them to GitHub.

## Additional Documentation

For more setup and implementation details, see:

- `backend/README.md`
- `frontend/README.md`
