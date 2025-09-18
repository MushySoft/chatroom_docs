Публичные операции над текущим пользователем.

## Текущий пользователь
`GET /auth/me` (Bearer)

**200 Response** 
```json
{ 
	"user": { 
		"id": "uuid", 
		"email": "user@mail.com", 
		"email_verified": true, 
		"name": "Alex", 
		"is_active": true, 
		"created_at": "...", 
		"updated_at": "..." 
	} 
}
```

## Обновление профиля
`PATCH /users/me (Bearer)`

**Request**

```json
{ 
	"name": "New Name" 
}
```

**200 Response**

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

**Ошибки**
400/422 — валидация
401 — неавторизован
