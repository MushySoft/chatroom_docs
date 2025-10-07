Публичные операции над текущим пользователем.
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
		"username": "...",
		"image": "...",
		"is_active": true, 
		"last_login_at": "...",
		"created_at": "...", 
		"updated_at": "..." 
	} 
}
```

**Ошибки**
400/422 — валидация
401 — неавторизован
