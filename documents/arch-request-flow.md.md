
# Request Flow

## 1. Incoming Request

Every request to a protected route (`/`, `/login`, `/todos/*`, `/board/*`) passes through `middleware.ts` before reaching any page or API handler.

## 2. Middleware Checks

```
Incoming request
       │
       ▼
middleware.ts reads `session` cookie
       │
       ├─ No cookie / invalid signature
       │       └─→ Redirect to /login
       │
       ├─ Valid session, role = user, path = /board/*
       │       └─→ Redirect to /todos?error=forbidden
       │
       ├─ Valid session, hitting /login
       │       └─→ Redirect to role home page (/board or /todos)
       │
       └─ Valid session, authorized path
               └─→ Continue to page / API handler
```

## 3. Login Flow

```
Client: POST /api/login { username, password }
       │
       ▼
app/api/login/route.ts
       │
       ├─ storage.findUser(username, password)
       │       ├─ Not found / wrong password → 401 { error }
       │       └─ Found → continue
       │
       ▼
auth.signSession({ id, username, role })
       │
       ▼
Set-Cookie: session=<token>; HttpOnly; SameSite=Lax; Max-Age=604800
       │
       ▼
200 { user: { id, username, role } }
```

## 4. Authenticated API Request

```
Client: GET /api/todos (with session cookie)
       │
       ▼
middleware.ts → passes through (valid session)
       │
       ▼
app/api/todos/route.ts
       │
       ├─ auth.getCurrentUser(request) → reads + verifies cookie
       │       └─ Invalid → 401
       │
       ├─ role = admin → return ALL todos
       │
       └─ role = user → return only todos where ownerId = user.id
```

## 5. Todo Mutation (PATCH / DELETE)

```
Client: PATCH /api/todos/:id { status: "done" }
       │
       ▼
app/api/todos/[id]/route.ts
       │
       ├─ getCurrentUser → 401 if unauthenticated
       ├─ storage.getTodoById(id) → 404 if not found
       ├─ todo.ownerId !== user.id AND role !== admin → 403
       │
       └─ storage.updateTodo(id, patch) → 200 { todo }
```

## 6. Logout Flow

```
Client: POST /api/logout
       │
       ▼
app/api/logout/route.ts
       │
       ▼
Set-Cookie: session=; Max-Age=0   (clears the cookie)
       │
       ▼
200 { ok: true }
```