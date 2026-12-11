
# ADR-001: Modular Monolith Architecture

## Status
Accepted

## Context
The application requires clear separation between
authentication, users, posts, and administration.

The initial release does not require independent
service deployment or distributed processing.

## Decision
Use a Modular Monolith for the backend.

## Alternatives
- Microservices
- Traditional Monolithic Structure
- Modular Monolith

## Rationale
- Simpler deployment.
- Easier local development.
- Clear module boundaries.
- Lower operational complexity.
- Easier transactional consistency.

## Consequences
Modules must maintain clear boundaries.
Shared business logic must not create tight coupling.
Future service extraction remains possible.
