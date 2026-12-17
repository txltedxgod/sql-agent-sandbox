# sql-agent-sandbox

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/sql-agent-sandbox/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/sql-agent-sandbox/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

Read-only SQLite sandbox (`set_authorizer`) with a keyword-to-SQL mapper over a sample `orders` table exposed via **FastAPI** (`sql_agent/api.py`).

## Highlights

- **Focused Python codebase** — structured around `.ruff_cache/ (0.17.5, CACHEDIR.TAG)`.
- **Automated verification** — includes local checks and GitHub Actions CI.
- **HTTP API** — exposes `3` documented route(s) including `GET /health`.

---

## Architecture

```mermaid
flowchart LR
    CLI[Client / HTTP] --> API[FastAPI / App Entrypoint]
    API --> SVC[Core Logic & Storage]
```

## Project layout

```text
.ruff_cache/ (0.17.5, CACHEDIR.TAG)
Dockerfile
docker-compose.yml
pyproject.toml
requirements.txt
sql_agent/ (__init__.py, agent.py, api.py)
tests/ (test_sql.py)
```

## Quick start

```bash
pip install -r requirements.txt
uvicorn sql_agent.api:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## API endpoints

- `GET /health`
- `POST /api/v1/query`
- `POST /api/v1/execute`

## Testing

```bash
ruff check .
pytest -v tests/
```

## License

[MIT](LICENSE)
