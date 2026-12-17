# sql-agent-sandbox

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/sql-agent-sandbox/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/sql-agent-sandbox/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

Read-only пісочниця SQLite (`set_authorizer`) із простим мапером ключових слів у SQL для тестової таблиці `orders` на **FastAPI** (`sql_agent/api.py`).

## Ключові особливості

- **Чітка структура на Python** — основні компоненти зосереджені в `.ruff_cache/ (0.17.5, CACHEDIR.TAG)`.
- **Автоматична перевірка** — локальні тести та GitHub Actions CI.
- **HTTP API** — надає `3` маршрутів, зокрема `GET /health`.

---

## Архітектура

```mermaid
flowchart LR
    CLI[Клієнт / HTTP] --> API[FastAPI / Точка входу]
    API --> SVC[Основна логіка та сховище]
```

## Структура проєкту

```text
.ruff_cache/ (0.17.5, CACHEDIR.TAG)
Dockerfile
docker-compose.yml
pyproject.toml
requirements.txt
sql_agent/ (__init__.py, agent.py, api.py)
tests/ (test_sql.py)
```

## Швидкий старт

```bash
pip install -r requirements.txt
uvicorn sql_agent.api:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## Ендпоїнти API

- `GET /health`
- `POST /api/v1/query`
- `POST /api/v1/execute`

## Тестування

```bash
ruff check .
pytest -v tests/
```

## Ліцензія

[MIT](LICENSE)
