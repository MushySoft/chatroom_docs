в этом документе описывается контракт **realtime**-подключения по websocket: url, авторизация, формат сообщений, события, подтверждения (ack), ретраи, порядок, presence/typing, лимиты и ошибки.

## 1) endpoint и апгрейд

```
GET wss://api.chatroom.mushysoft.ru/ws
```

**обязательные заголовки**

- `sec-websocket-protocol: chat.v1` — subprotocol (версионирование канала)
- `authorization: bearer <access_token>` — или см. query

**альтернатива (query)**

```
wss://api.example.com/ws?token=<jwt>&client_id=<uuid>&resume_from=<seq>&heartbeat=25
```

**компрессия**

- сервер может предлагать `permessage-deflate`
- клиенты могут включать; не обязательно

**cors / origin**

- веб-клиенты должны слать корректный `origin`
- мобилки — без `origin`

## 2) handshake

после апгрейда сервер шлет приветствие:

```json
{
  "t": "hello",
  "sid": "f4b6c7d8-7d9e-4f3a-91a2-1a2b3c4d5e6f",
  "server_time": "2025-09-22T07:15:30Z",
  "heartbeat": 25,               // seconds, серверный рекомендуемый интервал
  "resume_supported": true,
  "seq": 128,                    // current last sequence on server
  "user_id": "u_123"
}
```

клиент отвечает (один из вариантов):

```json
{
  "t": "ready",
  "client_id": "ios-3f2d...uuid",
  "resume_from": 120            // last seen seq on client, to replay missed
}
```

если `resume_from` указан и валиден — сервер **дошлет** события с `(resume_from, seq]` в порядке.

## 3) общий envelope сообщений

каждое сообщение (в любую сторону) имеет каноническую форму:

```json
{
  "t": "event_type",            // тип события
  "seq": 131,                   // монотонно растущий sequence (от сервера)
  "id": "cl_1703..." ,          // client-generated id (от клиента) 
  "ack": "sv_131",              // подтверждение клиентского id (от сервера)
  "ts": "2025-09-22T07:15:31Z", // iso8601
  "data": { ... }               // полезная нагрузка
}
```

- `seq` — присваивается **только сервером** исходящим событиям; обеспечивает порядок
- `id` — задается **клиентом** для команд, чтобы сервер мог делать idempotent-обработку
- `ack` — сервер возвращает `ack: <id>` в ответ на выполненную команду
- `ts` — время отправки/генерации события

## 4) типы событий

### 4.1. служебные

- `hello` — приветствие (см. выше)
- `ping` / `pong` — поддержание соединения
- `error` — ошибка уровня протокола (см. раздел ошибки)
- `ack` — отдельный короткий ack (необязательно; можно использовать поле `ack` внутри события)

### 4.2. комнаты/подписки

- `rooms.subscribe` (C→S)
```json
{ 
	"t": "rooms.subscribe", 
	"id": "cl_1", 
	"data": { 
		"rooms": [
			"room:42",
			"room:99"
		] 
	} 
}
```
- ответ:
```json
{ 
	"t": "rooms.subscribed", 
	"seq": 133, 
	"ack": "cl_1", 
	"data": { 
		"rooms": [
			"room:42",
			"room:99"
		] 
	} 
}
```
- `rooms.unsubscribe` (C→S)
```json
{ 
	"t": "rooms.unsubscribe",
	"id": "cl_2", 
	"data": { 
		"rooms": ["room:99"] 
	} 
}
```
- `rooms.snapshot` (S→C) — опционально, сервер может прислать текущую сводку по комнате (последние N сообщений, активные участники, курсор)
```json
{
  "t": "rooms.snapshot",
  "seq": 140,
  "data": {
	"room": "room:42",
	"messages": [ /* ... */ ],
	"cursor": "eyJzZXEiOjE0MH0="
  }
}
```
### 4.3. сообщения (чат)
- `message.send` (C→S)
```json
{
  "t": "message.send",
  "id": "cl_msg_777",         // client id for idempotency
  "data": {
	"room": "room:42",
	"text": "hello",
	"attachments": []         // optional
  }
}
```
- успешный ответ (S→C):
```json
{
  "t": "message.accepted",
  "seq": 150,
  "ack": "cl_msg_777",
  "data": {
	"temp_id": "cl_msg_777",
	"message_id": "m_901",
	"room": "room:42",
	"status": "queued"
  }
}
```
- дальнейшая доставка всем подписанным:
```json
{
  "t": "message.created",
  "seq": 151,
  "data": {
	"message_id": "m_901",
	"room": "room:42",
	"author_id": "u_123",
	"text": "hello",
	"created_at": "2025-09-22T07:16:10Z"
  }
}
```
- `message.edit` / `message.delete` (C→S) — по аналогии (передаем `message_id`)
- `message.received` (C→S) — delivery receipt (клиент получил и показал)
```json
{ 
	"t": "message.received", 
	"id": "cl_rx_1", 
	"data": { 
		"room": "room:42", 
		"message_id": "m_901" 
	} 
}
```
- `message.read` (C→S) — read receipt (прокрутил до-или открыл)
```json
{ 
	"t": "message.read", 
	"id": "cl_read_1", 
	"data": { 
		"room": "room:42", 
		"message_id": "m_901" 
	} 
}
```
- `message.receipts` (S→C) — агрегированные квитанции
```json
{
  "t": "message.receipts",
  "seq": 160,
  "data": {
	"room": "room:42",
	"message_id": "m_901",
	"received_by": ["u_234","u_345"],
	"read_by": ["u_234"]
  }
}
```
### 4.4. presence / typing

- `presence.set` (C→S)
```json
{ 
	"t": "presence.set", 
	"id": "cl_pr_1", 
	"data": { 
		"status": "online" // online | away | dnd | offline
	}
}
```
- `presence.diff` (S→C)
```json
{
  "t": "presence.diff",
  "seq": 200,
  "data": {
	"room": "room:42",
	"joins": ["u_234"],
	"leaves": ["u_999"],
	"states": { "u_234": "online" }
  }
}
```
- `typing.start` / `typing.stop` (C→S)
```json
{ 
	"t": "typing.start", 
	"id": "cl_tp_1", 
	"data": { 
		"room": "room:42" 
	} 
}
```
- `typing` (S→C)
```json
{ 
	"t": "typing", 
	"seq": 210, 
	"data": { 
		"room": "room:42", 
		"user_id": "u_234", 
		"state": "start" 
	} 
}
```
## 5) heartbeat (ping/pong)

**интервалы**
- сервер рекомендует интервал `heartbeat` в секундах в `hello`
- клиент шлет `ping` не реже указанного интервала (например, каждые 25s)

**формат**

```json
{ "t": "ping", "ts": "2025-09-22T07:17:00Z" }
{ "t": "pong", "ts": "2025-09-22T07:17:00Z" }
```

если `pong` не получен 2 интервальных окна подряд — **переподключение**.

## 6) порядок и очереди

- все события от сервера имеют монотонный `seq`
- клиент хранит `last_seq` (последний примененный)
- при реконнекте клиент передает `resume_from=last_seq`
- если сервер не может реплейнуть (история старше окна) — вернет `error` с `code=RESUME_NOT_POSSIBLE`; клиент делает **полный ресинк** (рест запросом http, см. раздел ниже)

## 7) идемпотентность и ack

- каждая команда C→S должна иметь `id` (uuid)
- сервер:
    - либо выполняет и отправляет событие с `ack=<id>`
    - либо, если такой `id` уже обработан, повторно отвечает **тем же результатом** (at-least-once → effectively exactly-once per id)
- если команда не получила `ack` в течении таймаута (например 10s) — клиент ретраит **с тем же id**

## 8) ошибки WS-протокола

ошибки совместимы с `05-errors.md`, но в компактном виде:

```json
{
  "t": "error",
  "seq": 171,                   // возможно
  "code": "AUTH_UNAUTHORIZED",  // из реестра кодов
  "status": 401,
  "detail": "bearer token expired",
  "request_id": "d8e1-...",
  "retryable": false
}
```

частые коды:

- `AUTH_UNAUTHORIZED` (401) — невалидный/протухший токен
- `AUTH_FORBIDDEN` (403) — нет прав в комнате
- `VALIDATION_FAILED` (400) — плохой payload
- `RATE_LIMITED` (429) — слишком много команд
- `INTERNAL_ERROR` (500) — внутренняя ошибка
- `RESUME_NOT_POSSIBLE` (409/422) — сервер не может реплейнуть gap

**закрытия соединения (close codes)**

- `1000` normal
- `1008` policy violation (auth/permissions)
- `1011` internal error
- `1009` message too big

## 9) лимиты

- максимальный размер одного payload: `64 KB` (binary/text)
- rate limits на команды C→S:
    - `message.send`: 20/10s/room
    - `typing.*`: 1/s/room
    - `presence.set`: 1/10s/user
    - `rooms.subscribe`: 5/s
- при превышении — `error` с `code=RATE_LIMITED` и `retry-after` в секундах в поле `hint`, либо заголовком при апгрейде

## 10) восстановление состояния (full resync)

если `resume` невозможен (большой gap):
1. клиент делает http-запросы:
    - `GET /rooms/{id}/messages?limit=50&cursor=...` (см. `06-pagination.md`)
    - `GET /rooms/{id}/state`
2. после синка клиент снова подключается к ws без `resume_from`

## 11) версии протокола

- subprotocol в апгрейде: `chat.v1` (обязателен)
- неразрушающие изменения допускаются (добавление новых полей)
- breaking — новая версия: `chat.v2`
- сервер может прислать:
```json
{ 
	"t": "error", 
	"code": "UNSUPPORTED_SUBPROTOCOL", 
	"detail": "use chat.v1" 
}
```

## 12) безопасность

- токен только через `authorization` или `?token=` (https/wss обязателен)
- в командах не передавать чувствительные данные
- ограничивать размер/частоту событий, включать `permessage-deflate`
- сервер валидирует `id` (uuid), `room` (access control), размеры `text/attachments`

## 13) тестовые сценарии (checklist)

- reconnect без потери событий (resume)
- duplicate client ids → idempotent ack
- нарушение rate → `RATE_LIMITED`
- попытка постороннего доступа в комнату → `AUTH_FORBIDDEN`
- большие истории → full resync по http
- network flap: несколько минут offline → корректный возврат в online, presence.diff
