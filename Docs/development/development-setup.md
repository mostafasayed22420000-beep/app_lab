
# Local Development Setup

## Prerequisites

- Windows with WSL2
- Ubuntu
- Node.js 24 LTS
- npm
- Git
- Docker Desktop
- VS Code

## Repository Setup

Clone the repository and enter the project directory.

## Node.js

Use the version specified in `.nvmrc`.

```bash
nvm use
```

## Environment Variables

Copy the example file:

```bash
cp .env.example .env
```

Set strong local-only passwords.

Never commit `.env`.

## Start Infrastructure

```bash
docker compose \
  --env-file .env \
  -f infra/local/compose.yaml \
  up -d
```

## Check Services

```bash
docker compose \
  --env-file .env \
  -f infra/local/compose.yaml \
  ps
```

## Stop Services

```bash
docker compose \
  --env-file .env \
  -f infra/local/compose.yaml \
  down
```

## Important

Do not use local development credentials
in staging or production.
