# Todo API

Base URL: `http://localhost:3000`

All endpoints require the `session` cookie (set by `POST /api/login`). Requests without a valid session return `401`.

`Todo.status` must be one of: `"todo"` | `"in_progress"` | `"done"`

---

## GET /api/todos

Returns todos for the authenticated user. Admins receive all todos; regular users receive only their own.

**Response — 200:**

```json
{
  "todos": [
    {
      "id": "abc123",
      "title": "Write tests",
      "status": "in_progress",
      "ownerId": "1"
    }
  ]
}
```

---

## POST /api/todos

Creates a new todo owned by the authenticated user. Status defaults to `"todo"`.

**Request body:**

```json
{ "title": "Buy groceries" }
```

**Response — 201:**

```json
{
  "todo": {
    "id": "xyz789",
    "title": "Buy groceries",
    "status": "todo",
    "ownerId": "2"
  }
}
```

---

## PATCH /api/todos/:id

Updates a todo's title, status, or both. Allowed for the todo's owner or an admin.

**Request body (all fields optional):**

```json
{
  "title": "Updated title",
  "status": "done"
}
```

**Response — 200:**

```json
{
  "todo": {
    "id": "xyz789",
    "title": "Updated title",
    "status": "done",
    "ownerId": "2"
  }
}
```

**Error responses:**

|Code|Reason|
|---|---|
|403|Authenticated user does not own this todo and is not admin|
|404|Todo not found|

---

## DELETE /api/todos/:id

Deletes a todo. Allowed for the todo's owner or an admin.

**Response — 200:**

```json
{ "ok": true }
```

**Error responses:**

|Code|Reason|
|---|---|
|403|Authenticated user does not own this todo and is not admin|
|404|Todo not found|

---

## Summary Table

|Method|Path|Auth|Body|Response|
|---|---|---|---|---|
|GET|`/api/todos`|Required|—|`{ todos: Todo[] }`|
|POST|`/api/todos`|Required|`{ title }`|`201 { todo }`|
|PATCH|`/api/todos/:id`|Owner or admin|`{ title?, status? }`|`{ todo }` / `403` / `404`|
|DELETE|`/api/todos/:id`|Owner or admin|—|`{ ok: true }` / `403` / `404`|

---

## Testing with curl

```bash
# Create a todo
curl -b cookies.txt -X POST http://localhost:3000/api/todos \
  -H "Content-Type: application/json" \
  -d '{"title":"My first todo"}'

# List todos
curl -b cookies.txt http://localhost:3000/api/todos

# Update status
curl -b cookies.txt -X PATCH http://localhost:3000/api/todos/xyz789 \
  -H "Content-Type: application/json" \
  -d '{"status":"done"}'

# Delete
curl -b cookies.txt -X DELETE http://localhost:3000/api/todos/xyz789

# Test unauthenticated (expect 401)
curl -X POST http://localhost:3000/api/todos \
  -H "Content-Type: application/json" \
  -d '{"title":"Should fail"}'
```