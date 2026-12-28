# Reedle

**A reading tracker and social platform.**

Reedle is a platform designed to help readers organize their reading activity, discover books, track their progress, and connect with other readers.

> 🚧 **Status:** Under active development.

## Overview

Reedle aims to combine personal reading management with social features in one platform.

Planned capabilities include:

- Personal library and reading lists
- Reading progress tracking
- Book discovery and information
- User profiles
- Social interactions and activity feeds
- Direct messaging

## Architecture

Reedle follows a **modular monolith** architecture with a separate frontend application.

```text
reedle/
├── backend/    # Java, Spring Boot
├── frontend/   # React, TypeScript
├── docs/       # Project documentation
└── .github/    # GitHub configuration
```

### Backend

- Java 21
- Spring Boot 4
- Maven
- PostgreSQL
- REST API
- Layered architecture

### Frontend

- React
- TypeScript
- Single Page Application (SPA)
- Client-Side Rendering (CSR)

### Backend modules

The backend is organized around the following business domains:

| Module | Responsibility |
|---|---|
| Auth | Authentication and authorization |
| Users | User accounts and profiles |
| Books | Book information and discovery |
| Library | Personal libraries and reading lists |
| Reading | Reading progress and activity |
| Social | Social relationships and interactions |
| Feed | Activity feed |
| Messaging | Direct messaging |

## Repository Structure

```text
reedle/
├── .github/
├── backend/
├── frontend/
├── docs/
├── .editorconfig
├── .gitattributes
├── .gitignore
└── README.md
```

## Development

### Local Infrastructure (Docker Compose)

1. Copy the environment template and adjust values if needed (`.env` is gitignored):

   ```bash
   cp .env.example .env
   ```

   On Windows PowerShell:

   ```powershell
   Copy-Item .env.example .env
   ```

2. Start PostgreSQL in the background:

   ```bash
   docker compose up -d
   ```

3. Check container status and health:

   ```bash
   docker compose ps
   docker compose logs -f db
   ```

4. Stop services (keeps database data in the `reedle_pgdata` volume):

   ```bash
   docker compose down
   ```

   To stop **and wipe** the local database volume:

   ```bash
   docker compose down -v
   ```

### Local Connection Details

When running the Spring Boot backend locally (e.g., from IntelliJ or Maven), connect to PostgreSQL on `localhost:<POSTGRES_PORT>` (default `5432`). Inside Docker Compose, other containers reach it using the service hostname `db:5432`.

> **Environment variables:** Never commit `.env` files containing real credentials. Document any new variables in `.env.example`.

## Project Status

Reedle is currently in its initial development stage. Architecture, infrastructure, and core functionality are being implemented incrementally.

## License

No license has been selected yet.
