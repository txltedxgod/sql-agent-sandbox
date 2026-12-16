# sql-agent-sandbox

[English](README.md) · [Українська](README.uk.md)

Read-only SQLite sandbox (`set_authorizer`) with a keyword-to-SQL mapper over a sample `orders` table exposed via **FastAPI** (`sql_agent/api.py`).

---

## Quick Start

```bash
pip install -r requirements.txt
uvicorn sql_agent.api:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## Testing & Linting

```bash
pip install -r requirements.txt pytest ruff httpx
ruff check .
pytest -v tests/
```

## License

[MIT](LICENSE)
