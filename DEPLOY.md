# Деплой через Dokploy

Инструкция для развёртывания сервиса Bitrix24 → Roistat → Metrika Client ID в [Dokploy](https://dokploy.com/).

## Что делает сервис

При создании сделки Битрикс24 вызывает webhook, сервис находит Metrika Client ID через Roistat и записывает его в пользовательское поле сделки.

```
Битrix24 ──HTTPS──► https://ваш-домен.ru/bitrix/deal-created
                          │
                       Traefik (Dokploy)
                          │
                          ▼
                    контейнер :8080
```

---

## Шаг 1. Создать Compose-сервис в Dokploy

1. **Projects** → проект → **Create Service** → **Compose**.
2. **Compose Type:** Docker Compose.
3. **Provider:** Git → репозиторий `bitrix24-webhook`.
4. **Branch:** `main`.
5. **Compose Path:** `./docker-compose.yml`.

---

## Шаг 2. Деплой

Нажмите **Save**, затем **Deploy**. Первый деплой может упасть без env — заполните переменные на следующем шаге и передеплойте.

---

## Шаг 3. Переменные окружения

На вкладке **Environment** добавьте:

```env
HOST=0.0.0.0
PORT=8080
WEBHOOK_SECRET=заменить-на-секрет

BITRIX_WEBHOOK_URL=https://ваш-портал.bitrix24.ru/rest/USER/WEBHOOK/
BITRIX_METRIKA_FIELD=UF_CRM_...
BITRIX_ROISTAT_VISIT_FIELD=UF_CRM_ROISTAT
MEGAFON_MATCH=megafon

ROISTAT_PROJECT_ID=301529
ROISTAT_API_KEY=заменить-на-api-key
```

| Переменная | Обязательно | Описание |
|------------|-------------|----------|
| `HOST` | да | Должен быть `0.0.0.0` — иначе контейнер не примет трафик от Traefik |
| `PORT` | да | `8080` — должен совпадать с портом в Domains / Advanced |
| `WEBHOOK_SECRET` | да | Секрет в URL webhook Битрикс24 |
| `BITRIX_WEBHOOK_URL` | да | Входящий REST webhook Битрикс24 с правами CRM |
| `BITRIX_METRIKA_FIELD` | да | Код поля сделки для Metrika Client ID |
| `BITRIX_ROISTAT_VISIT_FIELD` | нет | Поле с номером визита Roistat |
| `MEGAFON_MATCH` | нет | Фильтр по источнику сделки (пусто = все) |
| `ROISTAT_PROJECT_ID` | да | ID проекта Roistat |
| `ROISTAT_API_KEY` | да | API-ключ Roistat |

После изменения env нажмите **Redeploy**.

---

## Шаг 4. Домен и HTTPS

На вкладке **Domains** у сервиса `bitrix-roistat`:

1. **Add Domain**.
2. Укажите домен, например `bitrix-roistat.ваш-домен.ru`.
3. **Container Port:** `8080`.
4. HTTPS (Let's Encrypt) через Traefik — автоматически.

Подождите ~10–30 секунд после деплоя, пока Traefik получит сертификат.

---

## Шаг 6. Проверка

```bash
curl https://bitrix-roistat.ваш-домен.ru/health
```

Ожидаемый ответ:

```json
{"status": "ok"}
```

Проверка конфигурации (опционально, через Run Command в Advanced):

```bash
python check_config.py
```

---

## Шаг 7. URL для Битрикс24

```
https://bitrix-roistat.ваш-домен.ru/bitrix/deal-created?secret=WEBHOOK_SECRET
```

Подставьте свой домен и значение `WEBHOOK_SECRET` из Environment.

Этот URL укажите в исходящем webhook Битрикс24 на событие **создания сделки**.

---

## Логи и перезапуск

- **Logs** — stdout контейнера (запросы, ошибки, `status updated` / `skipped`).
- После смены env — **Redeploy** или **Restart**.
- **Deployments** — история сборок.

---

## Автодеплой из GitHub

На вкладке **Deployments** включите webhook: при push в выбранную ветку Dokploy пересоберёт контейнер автоматически.

---

## Troubleshooting

**502 Bad Gateway** — контейнер не слушает порт или упал. Проверьте Logs и что `HOST=0.0.0.0`.

**Invalid secret** — `WEBHOOK_SECRET` в Environment не совпадает с `?secret=` в URL Битрикс24.

**missing config values** в логах — не заполнены обязательные env-переменные.

**Bitrix profile failed** — неверный `BITRIX_WEBHOOK_URL` или истёк webhook.

**Roistat API failed** — неверный `ROISTAT_API_KEY` или `ROISTAT_PROJECT_ID`.
