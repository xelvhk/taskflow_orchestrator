# Taskflow Orchestrator

[Русская версия](README.ru.md)

[![CI](https://github.com/xelvhk/taskflow_orchestrator/actions/workflows/ci.yml/badge.svg)](https://github.com/xelvhk/taskflow_orchestrator/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-API-009688?logo=fastapi&logoColor=white)

Production-style FastAPI backend for reliable async task orchestration. The MVP exposes an API for durable `summarize_text` and `video_draft` jobs, executes them in Celery workers, persists state in PostgreSQL, and uses Redis for broker/locks.

## Problem

- Long-running work should not block API requests.
- Clients need idempotent task creation, durable status, retries, cancellation, and dead-letter recovery.
- Operational metrics should be available without exposing task payloads.

## Stack

- Python 3.12, FastAPI, Pydantic Settings
- PostgreSQL, SQLAlchemy, Alembic
- Redis, Celery worker, Celery beat
- Docker Compose, uv, Make
- pytest, ruff, GitHub Actions

## Quick Start

```bash
git clone https://github.com/xelvhk/taskflow_orchestrator.git
cd taskflow_orchestrator
cp .env.example .env
docker compose up --build
```

In another terminal, create a demo API key:

```bash
docker compose exec api python -m app.cli create-api-key --name demo
```

Use the printed key:

```bash
API_KEY="tf_..."

curl -X POST http://localhost:8000/tasks \
  -H "Content-Type: application/json" \
  -H "X-API-Key: $API_KEY" \
  -H "Idempotency-Key: article-001" \
  -d '{"type":"summarize_text","payload":{"text":"Taskflow turns slow work into reliable background jobs with retries."},"max_retries":3}'
```

Check status:

```bash
curl http://localhost:8000/tasks/{task_id} -H "X-API-Key: $API_KEY"
```

Or run the end-to-end smoke test after the stack is up:

```bash
make smoke
```

## API

- `GET /health` - process health.
- `GET /ready` - database readiness check.
- `GET /metrics` - Prometheus-style operational metrics.
- `POST /tasks` - create a task and enqueue it.
- `GET /tasks/{id}` - get status, result, error, and attempts.
- `GET /tasks?status=queued&limit=20&offset=0` - list tasks.
- `POST /tasks/{id}/cancel` - cancel `queued` or `retrying` tasks.
- `POST /tasks/{id}/replay` - move a `dead_letter` task back to `queued`.

All `/tasks` endpoints require `X-API-Key`. `POST /tasks` supports `Idempotency-Key`.

## Architecture

```mermaid
flowchart LR
    Client[API client] -->|X-API-Key| API[FastAPI]
    API --> DB[(PostgreSQL)]
    API -->|enqueue task id| Redis[(Redis broker)]
    Redis --> Worker[Celery worker]
    Worker --> DB
    Worker -->|retry countdown| Redis
    Beat[Celery beat] --> Redis
```

PostgreSQL is the business source of truth for task status, results, errors, and attempt history. Redis is runtime infrastructure only: Celery broker plus short-lived task locks.

State machine:

```text
queued -> running -> succeeded
queued -> running -> retrying -> running
queued -> running -> failed
queued -> running -> dead_letter
queued/retrying -> cancelled
dead_letter -> queued
```

## Demo

Create a `video_draft` task for the `VIDEO_PRODUCER` path:

```bash
curl -X POST http://localhost:8000/tasks \
  -H "Content-Type: application/json" \
  -H "X-API-Key: $API_KEY" \
  -H "Idempotency-Key: video-001" \
  -d '{"type":"video_draft","payload":{"source":"telegram","telegram":{"chat_id":"42","user_id":"7"},"brief":{"topic":"ai-video-factory portfolio","audience":"portfolio reviewers","cta":"subscribe","language":"en","target_platform":"youtube_shorts","duration_sec":60,"tone":"expert, practical","format":"9:16","review_required":true},"discussion":{"steps":[]},"tool":{"agent_role":"VIDEO_PRODUCER","adapter":"ai-video-factory"}},"max_retries":3}'
```

## Local Development

```bash
uv sync
uv run pytest
uv run ruff check .
make check
```

Run only the API locally:

```bash
uv run uvicorn app.main:app --reload
```

Run migrations:

```bash
uv run alembic upgrade head
```

Run a worker:

```bash
uv run celery -A app.workers.celery_app.celery_app worker --loglevel=info
```

## Roadmap

- [ ] Add OpenTelemetry traces.
- [ ] Add PostgreSQL-backed scheduled jobs beyond retry countdowns.
- [ ] Add admin endpoints for dead-letter replay.
- [ ] Add a real LLM summarization adapter behind the existing interface.

## Status

Active development

## License

License is not specified yet.
