Аутентификация: 
- email+password 
- коды на email (verify/reset) 
- Google OAuth (native id_token).

## Регистрация
`POST /auth/register`

**Request**

```json
{ 
	"email": "user@mail.com", 
	"password": "P@ssw0rd!", 
	"name": "Alex" 
}
```

**201 Response**

```json
{ 
	"user": { 
		"id": "uuid", 
		"email": "user@mail.com", 
		"email_verified": false, 
		"username": "...",
		"image": "...",
		"is_active": true, 
		"last_login_at": "...",
		"created_at": "...", 
		"updated_at": "..." 
	}
}
```

Если email занят → `409`.
## Запрос кода
`POST /auth/verify/request`

**Request**
```json
{
	"email": "user@mail.com",
}
```

**204 Response**
## Подтверждение кода
`POST /auth/verify/confirm`

**Request**

```json
{ 
	"email": "user@mail.com", 
	"code": "123456" 
}
```

**200 Response**

```json
{
	"user": { 
		"id": "uuid", 
		"email": "user@mail.com", 
		"email_verified": true, 
		"username": "...",
		"image": "...",
		"is_active": true, 
		"last_login_at": "...",
		"created_at": "...", 
		"updated_at": "..." 
	},
	"tokens": {
		"access": "...",
		"access_ttl": 600, // seconds
		"refresh": "...",
		"refresh_ttl": 250000, // seconds
	}
}
```

**Ошибки**

401 — CODE_INVALID / CODE_EXPIRED / ATTEMPTS_EXCEEDED.
## Логин
`POST /auth/login`

**Request**

```json
{ 
	"email": "user@mail.com",  // optional
	"username": "username",    // optional
	"password": "P@ssw0rd!" 
}
```

**200 Response**

```json
{ 
	"user": { 
		"id": "uuid", 
		"email": "user@mail.com", 
		"email_verified": false, 
		"username": "...",
		"image": "...",
		"is_active": true, 
		"last_login_at": "...",
		"created_at": "...", 
		"updated_at": "..." 
	},
	"tokens": {
		"access": "...",
		"access_ttl": 600, // seconds
		"refresh": "...",
		"refresh_ttl": 250000, // seconds
	}
}
```

**Ошибки**
400 — INVALID_REQUEST
401 — INVALID_CREDENTIALS
403 — EMAIL_NOT_VERIFIED
## Request Reset Password Code
`POST /auth/password/request` 

**Request**

```json
{ 
	"email": "..."
}
```

**204 Response**
## Confirm Password Code
`POST /auth/password/confirm`

**Request**

```json
{ 
	"email": "...",
	"code": "...",  
	"new_password": "NewP@ssw0rd!" 
}
```

**200 Response**

```json
{
	"status": "success"
}
```

## Refresh
`POST /auth/refresh`

**Request**
```json
{
	"refresh": ...
}
```

**200 Response**
```json
{
	"tokens": {
		"access": "...",
		"access_ttl": 600, // seconds
		"refresh": "...",
		"refresh_ttl": 250000, // seconds
	}
}
```

**Ошибки**
401 — INVALID_CREDENTIALS
## Logout
`POST /auth/logout`

**Request**
`NO BODY`

**200 Response**

```json
{
	"status": "success"
}
```

**Ошибки**
401 — INVALID_CREDENTIALS

## Текущий пользователь
`GET /auth/me` (Bearer)

**200 Response** 
```json
{ 
	"user": { 
		"id": "uuid", 
		"email": "user@mail.com", 
		"email_verified": false, 
		"username": "...",
		"image": "...",
		"is_active": true, 
		"last_login_at": "...",
		"created_at": "...", 
		"updated_at": "..." 
	}
}
```
## Google Sign-In (native id_token)
`POST /auth/google`

**Request**

```json
{ 
	"id_token": "eyJhbGciOiJSUzI1NiIsIn..." 
}
```

**200 Response**

```json
{ 
	"user": { 
		"id": "uuid", 
		"email": "user@mail.com", 
		"email_verified": false, 
		"username": "...",
		"image": "...",
		"is_active": true, 
		"last_login_at": "...",
		"created_at": "...", 
		"updated_at": "..." 
	},
	"tokens": {
		"access": "...",
		"access_ttl": 600, // seconds
		"refresh": "...",
		"refresh_ttl": 250000, // seconds
	}
}
```

**Ошибки**
401 — OAUTH_TOKEN_INVALID
409 — OAUTH_EMAIL_CONFLICT
