# Architecture

## Product

A Todo app used as a simple but realistic example for AI-assisted software delivery.

## Goals

- demonstrate a clean app architecture
- keep the domain simple enough for fast iteration
- provide enough structure to show planning, testing, and review flows
- serve as a reference repo for AI-native development practices

## Recommended stack

### Frontend
- Next.js
- TypeScript
- Tailwind CSS
- shadcn/ui

### Backend
- Next.js route handlers or a small API layer
- validation with a schema library
- server-side business logic separated from UI code

### Data
- PostgreSQL
- Prisma

### Testing
- Vitest for unit tests
- Playwright for end-to-end checks
- Testing Library for UI behavior when needed

### Delivery
- Docker for local reproducibility
- GitHub Actions for CI

## Domain model

### Core entities
- User
- Todo
- Project
- Label
- ActivityEvent

### Example relationships
- a User owns many Projects
- a Project owns many Todos
- a Todo can have many Labels
- an ActivityEvent records important changes for traceability

## Suggested boundaries

### UI layer
- pages and components
- presentation-only logic where possible
- no direct database access

### Domain layer
- business rules
- validation
- state transitions
- permission checks

### Data layer
- Prisma models
- repositories or query helpers
- database migrations

## API shape

Use a consistent API style:
- REST routes or route handlers
- stable request and response contracts
- explicit validation
- structured error responses

## Example features

- create, update, delete todos
- assign priority and due dates
- filter by status, project, and label
- view activity history
- search and sort tasks

## Design principles

- make state transitions explicit
- keep business rules close to the domain
- write tests for important behavior
- avoid coupling UI details to data access
- prefer small, understandable modules

## Non-goals for the example repo

- complex multi-tenant logic
- advanced workflow automation
- heavyweight infrastructure
- production secrets management
- unnecessary abstraction
