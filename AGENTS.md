# VetHub Architecture Guide

## Overview

VetHub is a full-stack veterinary clinic management application. It provides CRUD-style workflows for owners, pets, veterinarians, specialties, pet types, and visits. The system is split into a SvelteKit frontend in `client/` and a Spring Boot REST API in `server/`.

## Tech Stack

### Frontend

- SvelteKit with Svelte 5 and TypeScript
- Vite for development and builds
- Tailwind CSS for styling
- shadcn-svelte and Bits UI for UI primitives
- `openapi-fetch` for typed HTTP requests
- `openapi-typescript` for generating API types from the backend OpenAPI spec

### Backend

- Java 25
- Spring Boot
- Spring Web for REST endpoints
- Spring Data JPA and Hibernate for persistence
- Liquibase for database schema migrations and seed data
- H2 in-memory database by default for local/dev usage
- Spring Security for CORS and demo Basic Auth setup
- SpringDoc OpenAPI for API documentation and Swagger UI
- MapStruct for entity-to-DTO mapping
- Lombok for boilerplate reduction
- Gradle Kotlin DSL for build configuration

## Project Structure

```text
.
├── client/                  # SvelteKit frontend
│   ├── src/routes/          # Route-based pages
│   ├── src/lib/api/         # Typed API wrappers around openapi-fetch
│   ├── src/lib/components/  # Reusable UI and domain components
│   ├── src/lib/config/      # Frontend constants and API config
│   └── src/lib/types/       # Generated OpenAPI TypeScript types
├── server/                  # Spring Boot backend
│   ├── src/main/java/dev/ilionx/workshop/
│   │   ├── Application.java # Spring Boot entry point
│   │   ├── api/             # Domain API packages and path constants
│   │   └── common/          # Cross-cutting config, security, exceptions
│   └── src/main/resources/
│       ├── application.yml  # Main backend configuration
│       └── db/changelog/    # Liquibase changelogs
└── scripts/                 # Utility scripts, including OpenAPI sync
```

## Backend Organization

Backend features are organized by domain under `server/src/main/java/dev/ilionx/workshop/api/`:

- `owner/`: owners and owner-specific DTOs/validation
- `pet/`: pets and pet types
- `vet/`: veterinarians and specialties
- `visit/`: visits/appointments

Each domain generally follows this internal structure:

- `controller/`: Spring MVC REST controllers
- `service/`: transactional application logic
- `repository/`: Spring Data JPA repositories
- `model/`: JPA entities
- `model/request/`: incoming request DTOs
- `model/response/`: outgoing response DTOs
- `model/mapper/`: MapStruct mappers
- `model/validator/`: custom validators where needed

API paths are centralized in `api/Paths.java`. Routes are versioned under `/v1`, and the server uses `/api` as its servlet context path. Example full URL: `http://localhost:8080/api/v1/owners`.

## Frontend Organization

SvelteKit pages live in `client/src/routes/`. Domain-specific API wrappers live in `client/src/lib/api/`, for example `owner/OwnerController.ts`, `pet/PetController.ts`, and `vet/VetController.ts`. These wrappers should stay thin: they perform HTTP calls and basic response/error handling, while UI behavior remains in routes/components.

Generated OpenAPI types live in `client/src/lib/types/api.d.ts`. Friendly domain type aliases are re-exported from `client/src/lib/api/models.ts`.

## Layer Flow

The normal request flow is:

```text
SvelteKit route/component
  -> frontend API wrapper
  -> openapi-fetch client
  -> Spring REST controller
  -> service
  -> repository
  -> JPA entity/database
  -> mapper
  -> response DTO
  -> JSON response to frontend
```

For example, creating a pet for an owner calls `POST /api/v1/owners/{ownerId}/pets`. The controller receives `CreatePetRequest`, the service loads the `Owner` and `PetType`, creates a `Pet` entity, saves it through `PetRepository`, then maps the saved entity to `PetResponse`.

## Key Patterns And Conventions

- Use domain-based package organization rather than global technical packages.
- Keep controllers thin: parse HTTP inputs, delegate to services, map outputs.
- Put business rules and transaction boundaries in services.
- Use Spring Data repositories for database access.
- Keep JPA entities separate from API DTOs.
- Use request DTOs for incoming JSON and response DTOs for outgoing JSON.
- Use MapStruct mappers for entity-to-response conversion.
- Use Liquibase changelogs for all schema and seed-data changes.
- Use centralized path constants from `Paths.java` for backend route definitions.
- Keep frontend API wrappers small and typed; do not duplicate backend types manually.

## API Typing And Synchronization

The backend exposes OpenAPI documentation via SpringDoc:

- OpenAPI JSON: `/api/v1/public/docs`
- Swagger UI: `/api/v1/public/docs/openapi.html`

The frontend keeps its API types synchronized by downloading the backend OpenAPI spec and regenerating TypeScript declarations:

```sh
cd client
npm run download:api
npm run generate:api
```

`npm run sync:api` runs the repository sync script. The generated types are consumed by `openapi-fetch`, giving typed paths, request bodies, and responses.

## Local Communication

The backend defaults to `http://localhost:8080/api`. The frontend reads this from `VITE_SERVER_BASE_URL` or falls back to `http://localhost:8080`, then appends `/api`. Demo Basic Auth credentials default to `user:password` and are configurable with `VITE_API_USERNAME` and `VITE_API_PASSWORD`.

## Database

The default database is H2 in-memory, configured in `server/src/main/resources/application.yml`. Liquibase is enabled on startup and loads changelogs through `db/changelog/db.changelog-master.yaml`, which includes files under `db/changelog/changesets/`. The schema includes `owners`, `pets`, `pet_types`, `vets`, `specialties`, `vet_specialties`, and `visits`.

## Documentation

OpenAPI metadata is configured in `common/config/OpenAPIConfig.java`. Controllers use `@Tag` and `@Operation`; DTOs use `@Schema`. Keep these annotations updated when API behavior or payloads change, because the frontend type generation depends on the OpenAPI output.
