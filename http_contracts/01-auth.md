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
		"is_active": true, 
		"created_at": "...", 
		"updated_at": "..." 
	} 
}
```

Если email занят → `409`.
## Отправка кода (verify/reset)
`POST /auth/verify/code:send`

**Request**

```json
{ 
	"email": "user@mail.com", 
	"purpose": "verify_email_code" 
}
```

**202 Response**

```json
{ 
	"ok": true 
}
```
Для сброса пароля `purpose`: `"reset_password_code"`.
Даже если email не найден — возвращаем 202.
## Подтверждение кода
`POST /auth/verify/code:confirm`

**Request**

```json
{ 
	"email": "user@mail.com", 
	"purpose": "verify_email_code", 
	"code": "123456" 
}
```

**200 Response (verify)**

```json
{ 
	"ok": true, 
	"tokens": { 
		"access_token": "...", 
		"refresh_token": "...", 
		"token_type": "Bearer", 
		"expires_in": 900 
	}, 
	"user": { 
		"id": "uuid", 
		"email": "user@mail.com", 
		"email_verified": false, 
		"is_active": true, 
		"created_at": "...", 
		"updated_at": "..." 
	} 
}
```

**Ошибки**

401 — CODE_INVALID / CODE_EXPIRED / ATTEMPTS_EXCEEDED.
## Логин (email + password)
`POST /auth/login`

**Request**

```json
{ 
	"email": "user@mail.com", 
	"password": "P@ssw0rd!" 
}
```

**200 Response**

```json
{ 
	"tokens": { 
		"access_token": "...", 
		"refresh_token": "...", 
		"token_type": "Bearer", 
		"expires_in": 900 
	}, 
	"user": {
		"id": "uuid", 
		"email": "user@mail.com", 
		"email_verified": false, 
		"is_active": true, 
		"created_at": "...", 
		"updated_at": "..." 
	} 
}
```

**Ошибки**
401 — INVALID_CREDENTIALS
403 — EMAIL_NOT_VERIFIED
## Refresh
`POST /auth/refresh`

**Request**

```json
{ 
	"refresh_token": "..." 
}
```

**200 Response**

```json
{ 
	"tokens": { 
		"access_token": "...", 
		"refresh_token": "...", 
		"token_type": "Bearer", 
		"expires_in": 900 
	}, 
	"user": {
		"id": "uuid", 
		"email": "user@mail.com", 
		"email_verified": false, 
		"is_active": true, 
		"created_at": "...", 
		"updated_at": "..." 
	} 
}
```

**Ошибки**

401 — TOKEN_INVALID / TOKEN_EXPIRED
## Forgot / Reset Password
`POST /auth/password/forgot` 

**Request**

```json
{ 
	"email": "user@mail.com" 
} 
```

**202 Response**

```json
{ 
	"ok": true 
}
```

`POST /auth/password/reset` 

**Request**

```json
{ 
	"email": "...", 
	"code": "654321", 
	"new_password": "NewP@ssw0rd!" 
}
```

**200 Response**

```json
{ 
	"ok": true, 
	"tokens": {
		"access_token": "...", 
		"refresh_token": "...", 
		"token_type": "Bearer", 
		"expires_in": 900 
	}, 
	"user": {
		"id": "uuid", 
		"email": "user@mail.com", 
		"email_verified": false, 
		"is_active": true, 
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
	"tokens": {
		"access_token": "...", 
		"refresh_token": "...", 
		"token_type": "Bearer", 
		"expires_in": 900 
	}, 
	"user": {
		"id": "uuid", 
		"email": "user@mail.com", 
		"email_verified": false, 
		"is_active": true, 
		"created_at": "...", 
		"updated_at": "..." 
	} 
}
```

**Ошибки**
401 — OAUTH_TOKEN_INVALID
409 — OAUTH_EMAIL_CONFLICT
