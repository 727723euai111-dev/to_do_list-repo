# Auth API

Base URL: `http://localhost:3000`

All endpoints accept and return JSON. Auth endpoints do not require a session cookie unless noted.

---

## POST /api/login

Authenticates a user and sets the session cookie.

**Request body:**

```json
{ "username": "sivasakthi", "password": "12345" }
```

**Success response — 200:**

```json
{
  "user": {
    "id": "1",
    "username": "sivasakthi",
    "role": "admin"
  }
}
```

Sets `Set-Cookie: session=<token>; HttpOnly; SameSite=Lax; Max-Age=604800`.

**Error response — 401:**

```json
{ "error": "Invalid credentials" }
```

---

## POST /api/logout

Clears the session cookie. No request body needed.

**Response — 200:**

```json
{ "ok": true }
```

Sets `Set-Cookie: session=; Max-Age=0` to expire the cookie immediately.

---

## GET /api/me

Returns the currently authenticated user. Requires session cookie.

**Success response — 200:**

```json
{
  "user": {
    "id": "1",
    "username": "sivasakthi",
    "role": "admin"
  }
}
```

**Error response — 401:**

```json
{ "error": "Unauthorized" }
```

---

## Testing with curl

```bash
# Login
curl -c cookies.txt -X POST http://localhost:3000/api/login \
  -H "Content-Type: application/json" \
  -d '{"username":"sivasakthi","password":"12345"}'

# Get current user
curl -b cookies.txt http://localhost:3000/api/me

# Logout
curl -b cookies.txt -X POST http://localhost:3000/api/logout
```