# Taskflow Orchestrator

[English version](README.md)

[![CI](https://github.com/xelvhk/taskflow_orchestrator/actions/workflows/ci.yml/badge.svg)](https://github.com/xelvhk/taskflow_orchestrator/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-API-009688?logo=fastapi&logoColor=white)

Production-style backend на FastAPI для надёжной оркестрации асинхронных задач. MVP позволяет создавать durable задачи `summarize_text` и `video_draft`, выполнять их в Celery workers, хранить состояние в PostgreSQL и использовать Redis как broker/locks.

## Проблема

- Долгие операции не должны блокировать API-запросы.
- Клиентам нужны идемпотентное создание задач, durable status, retry, cancellation и dead-letter recovery.
- Операционные метрики должны быть доступны без раскрытия payload задач.

## Стек

- Python 3.12, FastAPI, Pydantic Settings
- PostgreSQL, SQLAlchemy, Alembic
- Redis, Celery worker, Celery beat
- Docker Compose, uv, Make
- pytest, ruff, GitHub Actions

## Быстрый старт

```bash
git clone https://github.com/xelvhk/taskflow_orchestrator.git
cd taskflow_orchestrator
cp .env.example .env
docker compose up --build
```

В другом терминале создайте demo API key:

```bash
docker compose exec api python -m app.cli create-api-key --name demo
```

Используйте выведенный ключ:

```bash
API_KEY="tf_..."

curl -X POST http://localhost:8000/tasks \
  -H "Content-Type: application/json" \
  -H "X-API-Key: $API_KEY" \
  -H "Idempotency-Key: article-001" \
  -d '{"type":"summarize_text","payload":{"text":"Taskflow turns slow work into reliable background jobs with retries."},"max_retries":3}'
```

Проверить статус:

```bash
curl http://localhost:8000/tasks/{task_id} -H "X-API-Key: $API_KEY"
```

Или запустить end-to-end smoke test после старта Docker Compose:

```bash
make smoke
```

## API

- `GET /health` - проверка, что процесс жив.
- `GET /ready` - readiness check с проверкой соединения с БД.
- `GET /metrics` - operational metrics в Prometheus-style формате.
- `POST /tasks` - создать задачу и поставить её в очередь.
- `GET /tasks/{id}` - получить статус, результат, ошибку и историю попыток.
- `GET /tasks?status=queued&limit=20&offset=0` - список задач с фильтрацией и пагинацией.
- `POST /tasks/{id}/cancel` - отменить задачу в статусе `queued` или `retrying`.
- `POST /tasks/{id}/replay` - вернуть задачу из `dead_letter` обратно в `queued`.

Все `/tasks` endpoints требуют `X-API-Key`. `POST /tasks` поддерживает `Idempotency-Key`.

## Архитектура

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

PostgreSQL является бизнесовым source of truth для статусов задач, результатов, ошибок и истории попыток. Redis используется только как runtime-инфраструктура: Celery broker и короткоживущие locks.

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

Создать `video_draft` задачу для `VIDEO_PRODUCER` path:

```bash
curl -X POST http://localhost:8000/tasks \
  -H "Content-Type: application/json" \
  -H "X-API-Key: $API_KEY" \
  -H "Idempotency-Key: video-001" \
  -d '{"type":"video_draft","payload":{"source":"telegram","telegram":{"chat_id":"42","user_id":"7"},"brief":{"topic":"ai-video-factory portfolio","audience":"portfolio reviewers","cta":"subscribe","language":"en","target_platform":"youtube_shorts","duration_sec":60,"tone":"expert, practical","format":"9:16","review_required":true},"discussion":{"steps":[]},"tool":{"agent_role":"VIDEO_PRODUCER","adapter":"ai-video-factory"}},"max_retries":3}'
```

## Локальная разработка

```bash
uv sync
uv run pytest
uv run ruff check .
make check
```

Запустить только API локально:

```bash
uv run uvicorn app.main:app --reload
```

Применить миграции:

```bash
uv run alembic upgrade head
```

Запустить worker:

```bash
uv run celery -A app.workers.celery_app.celery_app worker --loglevel=info
```

## Roadmap

- [ ] Добавить OpenTelemetry traces.
- [ ] Добавить PostgreSQL-backed scheduled jobs помимо retry countdowns.
- [ ] Добавить admin endpoints для replay задач из `dead_letter`.
- [ ] Добавить реальный LLM summarization adapter за существующим интерфейсом.

## Статус

Active development

## Лицензия

Лицензия пока не указана.
