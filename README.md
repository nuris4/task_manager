# Task Manager API

REST API для управления задачами, написанный на FastAPI с подключением к базе данных PostgreSQL.

## Стек технологий
- Python
- FastAPI
- PostgreSQL
- SQLAlchemy / Pydantic (если используешь)

## Структура проекта
- `app/` — основной код приложения (`main.py`, `database.py`, `models.py`, `schemas.py`)
- `.env.example` — шаблон переменных окружения
- `requirements.txt` — список зависимостей

## Как запустить локально

1. Клонируйте репозиторий и перейдите в папку проекта:
   ```bash
   git clone [https://github.com/muris4/task_manager.git](https://github.com/muris4/task_manager.git)
   cd task_manager
