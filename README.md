# Ecommerce Platform

A full-stack ecommerce application for managing products, processing CSV imports, and completing customer orders.

## Overview

The platform is split into a FastAPI backend and a React frontend, backed by PostgreSQL and packaged with Docker Compose.

**Backend**
- FastAPI REST API
- PostgreSQL with Alembic migrations
- Clean Architecture with domain, application, infrastructure, and presentation layers
- Product catalog, CSV import, cart, checkout, and order management
- Optimistic concurrency, idempotent checkout, and RFC 9457 problem responses
- Unit, integration, and API test suites

**Frontend**
- React 19 with TypeScript
- TanStack Router, Query, Table, Form, and Store
- Zod form validation
- Tailwind CSS
- Responsive light, dark, and system themes

## Features

- Product creation, editing, archiving, and search
- Server-side pagination and filtering
- Full-text and fuzzy product search
- CSV import with validation, dry-run mode, and row-level results
- Product image uploads and remote image processing
- Shopping cart and server-calculated totals
- Weight-based shipping calculation
- Simulated payment processing
- Idempotent order creation
- OpenAPI documentation and health endpoints
- Docker-based local development

## Technology

| Area | Technology |
|---|---|
| Backend | Python 3.13, FastAPI, SQLAlchemy, Pydantic |
| Database | PostgreSQL 17, Alembic |
| Frontend | React 19, TypeScript, Vite |
| State and routing | TanStack Router, Query, Table, Form, and Store |
| Validation | Zod and Pydantic |
| Styling | Tailwind CSS |
| Testing | Pytest, Testcontainers, Vitest, Testing Library |
| Deployment | Docker and Docker Compose |

## Getting Started

### Docker

Requirements:

- Docker with Docker Compose v2
- `make`
- Python 3

Create environment configuration and start the complete stack:

```bash
make up
```

Load the included sample catalog:

```bash
make seed
```

Available services:

| Service | URL |
|---|---|
| Web application | http://localhost:8080 |
| API | http://localhost:8000 |
| OpenAPI documentation | http://localhost:8000/docs |
| Readiness check | http://localhost:8000/health/ready |

Stop the stack:

```bash
make down
```

To remove containers and application volumes:

```bash
make clean
```

### Manual Docker Startup

```bash
printf 'POSTGRES_PASSWORD=%s\n' "$(openssl rand -hex 16)" > .env
docker compose up --build -d
docker compose --profile seed run --rm seed
```

## Local Development

Requirements:

- Python 3.13
- uv
- Node.js 22.12 or newer
- Docker

Install dependencies:

```bash
make install
```

Start PostgreSQL:

```bash
make dev-db
```

Run the API and frontend in separate terminals:

```bash
make dev-api
make dev-web
```

The API runs on port `8000` and the Vite development server runs on port `5173`.

Import sample data for local development:

```bash
make dev-seed
```

## API

The REST API is versioned under `/api/v1`.

| Resource | Operations |
|---|---|
| Products | Search, create, read, update, archive |
| Images | Upload, replace, import from URL, remove |
| Imports | Upload CSV and generate a row-level report |
| Checkout | Quote a cart |
| Orders | Create, replay, list, and retrieve |
| Health | Liveness and readiness probes |

Interactive API documentation is available at `/docs`, and the machine-readable schema is available at `/openapi.json`.

## Project Structure

```text
backend/
  src/ecommerce/
    domain/         Business entities and rules
    application/    Use cases and interface ports
    infrastructure/ Database, storage, payment, and image adapters
    presentation/   FastAPI routes and schemas
  migrations/       Alembic migrations
  tests/            Unit, integration, and API tests
frontend/
  src/
    app/            Application shell and routing
    features/       Catalog, cart, checkout, orders, and imports
    shared/         Shared UI and utilities
data/
  products-sample.csv
  products-sample-images.csv
docker-compose.yml
Makefile
```

## Configuration

Copy `.env.example` to `.env` before starting Docker Compose. The Make targets generate a password automatically.

Backend settings use the `APP_` prefix. The available settings and defaults are documented in [`backend/src/ecommerce/infrastructure/config.py`](backend/src/ecommerce/infrastructure/config.py).

Important settings include:

| Setting | Purpose |
|---|---|
| `APP_DATABASE_URL` | PostgreSQL connection URL |
| `APP_CORS_ORIGINS` | Allowed browser origins |
| `APP_LOG_LEVEL` | Application log level |
| `APP_LOG_FORMAT` | JSON or text logging |
| `APP_MEDIA_BACKEND` | Local or S3-compatible media storage |

## Quality Checks

Run the complete lint, type-check, and test suite:

```bash
make check
```

Run individual checks:

```bash
make lint
make typecheck
make test
```

Backend integration tests use PostgreSQL through Testcontainers. Set `TEST_DATABASE_URL` to use an existing test database instead.

## Sample Data

The repository includes CSV files in [`data`](data):

- `products-sample.csv`: catalog rows with validation examples
- `products-sample-images.csv`: the same catalog with image URLs and credits

Importing a catalog in a transaction reports created, updated, unchanged, skipped, and failed rows.
