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

Development instructions will be added as the project structure and infrastructure are established.

## Project Status

Reedle is currently in its initial development stage. Architecture, infrastructure, and core functionality are being implemented incrementally.

## License

No license has been selected yet.
