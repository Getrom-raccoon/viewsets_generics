# LMS API (viewsets_generics)

Проект для онлайн-обучения с DRF, JWT, Celery, Stripe, Telegram-ботом.

## Запуск через Docker Compose

1. Скопируйте `.env.exemple` в `.env` и заполните реальными значениями.
2. Убедитесь, что порты 8000, 5432, 6379 свободны.
3. Выполните:

```bash
docker-compose up --build