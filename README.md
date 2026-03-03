# Сервис сбора тарифов WB и выгрузки в Google Sheets

## Запуск

1. Скопируйте `.env.example` в `.env` и заполните реальными данными:
   - `WB_API_TOKEN` – токен Wildberries.
   - `GOOGLE_SERVICE_ACCOUNT_JSON` – JSON-ключ сервисного аккаунта Google.
   - `GOOGLE_SHEET_IDS` – идентификаторы таблиц через запятую.

2. Выполните:
   ```bash
   docker compose up -d