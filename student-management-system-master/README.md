# Student Management System

Spring Boot (Maven) project for managing students.

## Features
- REST API: `/api/students`
- H2 database (file-based) for persistence during local development
- Static frontend served from Spring Boot (`src/main/resources/static`)

## Tech Stack
- Java 17
- Spring Boot 3.2.x
- Spring Data JPA
- H2 Database

## Build
```bash
./mvnw test
./mvnw package
```

## Run locally
```bash
./mvnw spring-boot:run
```

Default server port is configured in `src/main/resources/application.properties`:
- `server.port=9090`

After starting, open:
- `http://localhost:9090/` (static frontend)

## Notes about the database
The project uses file-based H2 stored under the `data/` directory.
These database files and `target/` are ignored by Git and should not be committed.

## GitHub Actions
A CI workflow is configured at `.github/workflows/ci.yml` to build and run tests on every push/PR to `main`.

