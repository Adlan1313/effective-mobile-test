# Effective Mobile Test Task

## Описание

Production-ready версия простого веб-приложения.

Архитектура:

Client → Nginx (reverse proxy, :80) → Backend (Python, :8080)

Backend доступен только внутри docker-сети.

---

## Запуск

```bash
docker compose up --build -d
