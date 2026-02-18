# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Run application
make run          # go run cmd/main.go (port 8080 by default)
make build        # build binary to ./todo-api
make clean        # remove build artifacts

# Database (requires Docker)
make db-start     # supabase start
make db-stop      # supabase stop
make db-up        # run migrations
make db-reset     # full reset: stop → start → migrate
```

No test or lint commands are currently configured.

## Architecture

Layered architecture with dependency injection:

```
HTTP (Gorilla Mux) → Handlers → Services → Repository → PostgreSQL
```

- **`cmd/main.go`** — entry point; registers routes, applies global middleware (CORS, JSON content-type)
- **`config/config.go`** — loads `.env` via godotenv; exposes `Config` struct with `DB_URL` and `PORT`
- **`models/todo.go`** — data model (`Todo`) and request DTOs (`CreateTodoRequest`, `UpdateTodoRequest`)
- **`db/todoDb.go`** — `TodoRepository` interface + PostgreSQL implementation
- **`services/todoService.go`** — business logic and validation; sits between handlers and repository
- **`handlers/todoHandler.go`** — HTTP handlers; decode requests, call service, write JSON responses

The `TodoRepository` interface is defined in `db/` and consumed by `services/`, enabling easy swapping of the database layer.

## Local Development

Requires Docker and the Supabase CLI. Run `make db-start` before `make run`.

The `.env` file must define `DB_URL`. Current default points to the Supabase connection pooler at `localhost:54329`. Supabase Studio is available at `http://localhost:54323`.

Database schema lives in `supabase/migrations/` and uses the `gocourse` schema (table: `gocourse.todos`).

## Stack

- Go 1.24, Gorilla Mux, lib/pq (PostgreSQL driver), godotenv
- Supabase (local PostgreSQL 15 via Docker)
- API artifacts (HAR format) in `artifacts/` for REST client import
