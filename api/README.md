# TLC Demo Application – Backend API (Quarkus)

This project is the backend API of the TLC Demo application, developed with **Quarkus**.
It exposes a REST API consumed by an Angular frontend and relies on several external services.

## Technical stack

- Java 17
- Quarkus 3.x
- MySQL (database)
- Flyway (database migrations)
- Etherpad (collaborative pad)
- SMTP (mail service)
- Docker & Docker Compose
- Native executable (GraalVM)

---

## Architecture overview

The application is deployed using Docker Compose and follows a cloud-native architecture:

- **Frontend**: Angular application served by nginx
- **Reverse proxy**: nginx routes `/api` requests to the backend
- **Backend**: Quarkus REST API (native executable)
- **Database**: MySQL
- **External services**: Etherpad and SMTP

The backend is **not exposed directly** and is only reachable through the nginx gateway.

---

## Running the application with Docker (recommended)

### 1. Build the native executable

The backend is packaged as a native executable to reduce startup time and memory usage.

#```bash
./mvnw package -Pnative

---
### 2. Start the full stack

From the root project directory:

docker compose build
docker compose up

The application is then available at:

http://localhost:8080

All API calls are proxied through nginx using the /api path.


## For local development without Docker:

./mvnw quarkus:dev
