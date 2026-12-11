
# ADR-002: PostgreSQL

## Status
Accepted

## Context
SocialApp requires relational data,
foreign keys, transactions, and indexes.

## Decision
Use PostgreSQL as the primary database.

## Alternatives
- MySQL
- MongoDB
- PostgreSQL

## Rationale
- Strong relational integrity.
- Transaction Support.
- Mature indexing capabilities.
- JSON support where needed.
- Managed AWS RDS support.

## Consequences
Database migrations must be version-controlled.
Queries and indexes must be reviewed.
Production backups must be configured.
