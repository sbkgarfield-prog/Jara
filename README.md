# Club SaaS (Booking + VIP + Menu + Events + Bonus + Push)

Монорепозиторий с компонентами:

- `backend/` Express API + PostgreSQL (JWT, миграции, тесты, FCM)
- `bot/` Telegram бот на Telegraf (русский UI, бронирование/VIP/меню/афиша/бонусы)
- `frontend/` React PWA (страницы, SMS-авторизация, история, Firebase push, offline)
- `nginx/` reverse proxy + SSL-терминация (пример конфига)
- `docker-compose.yml` локальный/прод окружение

## Быстрый старт (локально через Docker)

1) Скопировать env:

```bash
copy .env.example .env
copy backend\.env.example backend\.env
copy bot\.env.example bot\.env
copy frontend\.env.example frontend\.env
```

2) Запуск:

```bash
docker compose up --build
```

Откроется:

- PWA: `http://localhost/`
- API: `http://localhost/api/v1/health`

## Документация

- OpenAPI контракт: `docs/openapi.yaml`
- Деплой/SSL: `docs/DEPLOYMENT.md`

