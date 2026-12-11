
# ADR-003: Server-side Sessions

## Status
Accepted

## Context
SocialApp is a browser-based application.
The initial version does not require
independent third-party API clients.

## Decision
Use opaque server-side sessions.

## Session Transport
Secure HttpOnly Cookies.

## Session Store
Redis.

## Security Controls
- Secure Cookie.
- HttpOnly Cookie.
- SameSite=Lax.
- Session Rotation.
- Session Expiration.
- Logout Revocation.
- CSRF Protection.

## Consequences
Backend instances require shared session storage.
Redis availability becomes important.
Session lifecycle must be managed centrally.
