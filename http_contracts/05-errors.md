в этом документе описывается единый формат ошибок api, набор кодов и правила обработки на клиентах.

## Общий формат ответа об ошибке

все ошибки возвращаются в json по схеме , совместимой с rfc _problem details_:

```json
{
  "status": 400,
  "code": "VALIDATION_FAILED",
  "detail": "one or more fields are invalid",
  "request_id": "1b2c3d4e-...-abcd",
  "fields": [
    { "field": "email", "message": "invalid email format", "code": "invalid_format" },
    { "field": "password", "message": "too short, min 8", "code": "too_short", "min": 8 }
  ],
  "hint": "fix invalid fields and retry",
}
```

### Поля

- `status` — http статус
- `code` — стабильный машинный код (см. раздел ниже)
- `detail` — детальное описание ситуации
- `request_id` — корреляционный id запроса (см. заголовки)
- `fields[]` — список ошибок конкретных полей (только для 400)
- `hint` — необязательная подсказка

### Заголовки

- `x-request-id` — клиент может прислать свой (uuid), сервер всегда возвращает его обратно. если не прислали — сервер сгенерирует.
- `retry-after` — для 429/503 с числом секунд или http-дата
- `x-rate-limit-limit`, `x-rate-limit-remaining`, `x-rate-limit-reset` — опционально для лимитов

клиент обязан прокидывать `x-request-id` в логи и багрепорты.

---
## Соответствие http статусов и кодов

|http|когда|общий `code`|
|---|---|---|
|400|ошибки валидации входных данных|`VALIDATION_FAILED`|
|401|невалидная авторизация / токен|`AUTH_UNAUTHORIZED`|
|403|нет прав|`AUTH_FORBIDDEN`|
|404|ресурс не найден|`RESOURCE_NOT_FOUND`|
|405|метод не поддерживается|`METHOD_NOT_ALLOWED`|
|409|конфликт состояния (дубликат, версия)|`CONFLICT`|
|410|ресурс удален|`RESOURCE_GONE`|
|415|неподдерживаемый media type|`UNSUPPORTED_MEDIA_TYPE`|
|422|семантическая ошибка (бизнес-правила)|`UNPROCESSABLE_ENTITY`|
|429|превышен лимит|`RATE_LIMITED`|
|500|внутренняя ошибка|`INTERNAL_ERROR`|
|502|ошибка апстрима|`BAD_GATEWAY`|
|503|сервис недоступен / плановые работы|`SERVICE_UNAVAILABLE`|
|504|таймаут апстрима|`GATEWAY_TIMEOUT`|

---
## Реестр кодов (стабильные machine codes)

### auth / security

- `AUTH_UNAUTHORIZED`
- `AUTH_FORBIDDEN`
- `AUTH_TOKEN_EXPIRED`
- `AUTH_TOKEN_MALFORMED`
- `AUTH_REFRESH_REVOKED`
- `AUTH_OAUTH_INVALID_CODE`
- `AUTH_2FA_REQUIRED`

### validation

- `VALIDATION_FAILED`
    - field codes в `fields[].code`: `required`, `invalid_format`, `too_short`, `too_long`, `out_of_range`, `duplicate`, `not_unique`, `enum_value`, `conflict_state`

### resources

- `RESOURCE_NOT_FOUND`
- `RESOURCE_GONE`
- `RESOURCE_LOCKED` (например , обновление в гонке)

### business / domain

- `BUSINESS_RULE_VIOLATION`
- `INSUFFICIENT_FUNDS`
- `LIMIT_EXCEEDED`

### rate / availability

- `RATE_LIMITED`
- `SERVICE_UNAVAILABLE`
- `GATEWAY_TIMEOUT`

### generic

- `CONFLICT`
- `METHOD_NOT_ALLOWED`
- `UNSUPPORTED_MEDIA_TYPE`
- `INTERNAL_ERROR`

коды стабильные и не зависят от языка сообщений.

---

## Примеры

### 400 validation

```json
{
  "status": 400,
  "code": "VALIDATION_FAILED",
  "detail": "email and password are invalid",
  "instance": "/auth/register",
  "request_id": "5fa2e7cb-...",
  "fields": [
    { "field": "email", "message": "invalid email format", "code": "invalid_format" },
    { "field": "password", "message": "too short, min 8", "code": "too_short", "min": 8 }
  ]
}
```

### 401 unauthorized

```
status: 401
www-authenticate: Bearer realm="api", error="invalid_token", error_description="token expired"
```

```json
{
  "status": 401,
  "code": "AUTH_UNAUTHORIZED",
  "detail": "bearer token expired",
  "request_id": "32d1-..."
}
```

### 403 forbidden

```json
{
  "status": 403,
  "code": "AUTH_FORBIDDEN",
  "detail": "missing role admin",
  "request_id": "e1f4-..."
}
```

### 404 not found

```json
{
  "status": 404,
  "code": "RESOURCE_NOT_FOUND",
  "detail": "item 123 not found",
  "request_id": "c7a8-..."
}
```

### 409 conflict

```json
{
  "status": 409,
  "code": "CONFLICT",
  "detail": "email already taken",
  "request_id": "9bd2-..."
}
```

### 429 rate limited

```
status: 429
retry-after: 30
x-rate-limit-limit: 100
x-rate-limit-remaining: 0
x-rate-limit-reset: 1727012345
```

```json
{
  "status": 429,
  "code": "RATE_LIMITED",
  "detail": "try again later",
  "request_id": "ab12-..."
}
```

### 503 service unavailable (плановые работы)

```
status: 503
retry-after: Sun, 22 Sep 2025 14:00:00 GMT
```

```json
{
  "status": 503,
  "code": "SERVICE_UNAVAILABLE",
  "detail": "maintenance in progress",
  "request_id": "d1aa-..."
}
```

### 500 internal

```json
{
  "status": 500,
  "code": "INTERNAL_ERROR",
  "detail": "unexpected error",
  "request_id": "f00d-..."
}
```

---

## Правила для серверов

- всегда возвращай `x-request-id`. если клиент не прислал — сгенерируй.
- детальные причины валидации давай через `fields[]`.
- текстовые `message` в полях — для дебага. на клиенте лучше маппить по `code`.
- в 401 добавляй `www-authenticate` с деталями.
- никогда не раскрывай внутренние стеки в `detail`. логи — только на сервере.
- коды и форма ответа стабильны между версиями api.

---

##  Правила для клиентов (мобилки)

- логируй `request_id` вместе с url , методом и статусом.
- показывай пользователю текст в зависимости от `code` , а не `detail`.
- при `AUTH_TOKEN_EXPIRED` пробуй рефреш один раз , потом логаут.
- при `VALIDATION_FAILED` подсвечивай поля по `fields[].field` и локализуй по `fields[].code`.
- не ретраить небезопасные действия без идемпотентности (см. ниже).

---
## Backward compatibility

- добавление новых полей в ошибку — допустимо
- переименование существующих полей и кодов — только с major версией api
- `code` и `fields[].code` считаем контрактными
