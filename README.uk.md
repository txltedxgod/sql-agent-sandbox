# sql-agent-sandbox

[English](README.md) · [Українська](README.uk.md)

Read-only пісочниця SQLite (`set_authorizer`) із простим мапером ключових слів у SQL для тестової таблиці `orders` на **FastAPI** (`sql_agent/api.py`).

---

## Швидкий старт

```bash
pip install -r requirements.txt
uvicorn sql_agent.api:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## Тестування та лінтинг

```bash
pip install -r requirements.txt pytest ruff httpx
ruff check .
pytest -v tests/
```

## Ліцензія

[MIT](LICENSE)
