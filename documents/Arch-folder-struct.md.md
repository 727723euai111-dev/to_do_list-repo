# Folder Structure

```
.
├── app/
│   ├── api/
│   │   ├── login/route.ts        # POST /api/login
│   │   ├── logout/route.ts       # POST /api/logout
│   │   ├── me/route.ts           # GET  /api/me
│   │   └── todos/
│   │       ├── route.ts          # GET, POST /api/todos
│   │       └── [id]/route.ts     # PATCH, DELETE /api/todos/:id
│   ├── board/                    # Admin-only Kanban board page
│   ├── todos/                    # Authenticated user todo list page
│   ├── login/                    # Login form page
│   ├── components/Nav.tsx        # Shared navigation component
│   ├── layout.tsx                # Root layout
│   ├── page.tsx                  # / → redirects based on session
│   └── globals.css               # Global styles
│
├── lib/
│   ├── auth.ts                   # HMAC session logic, getCurrentUser
│   └── storage.ts                # JSON file CRUD helpers
│
├── data/
│   ├── users.json                # Seeded users (committed to repo)
│   └── todos.json                # Persisted todos (gitignored in production)
│
├── middleware.ts                 # Runs on every matched request
│
├── tests/
│   ├── auth.test.ts              # Token signing/verification + login tests
│   ├── storage.test.ts           # JSON CRUD tests against fixture data
│   └── access-control.test.ts   # Pure rule checks for board/todo access
│
├── package.json
├── tsconfig.json
├── jest.config.js
└── next.config.js
```

## Key File Responsibilities

### `middleware.ts`

Runs before every request to `/`, `/login`, `/todos/*`, `/board/*`. Handles:

- Unauthenticated users → redirect to `/login`
- Non-admin users hitting `/board` → redirect to `/todos?error=forbidden`
- Authenticated users hitting `/login` → redirect to their home page

### `lib/auth.ts`

Contains all session logic:

- `signSession(payload)` — creates `base64url(payload).base64url(HMAC)`
- `verifySession(token)` — validates signature, returns payload or `null`
- `getCurrentUser(request)` — reads the `session` cookie and returns the user

### `lib/storage.ts`

File-based persistence helpers:

- `getUsers()`, `findUser()`, `getUserById()`
- `getTodos()`, `addTodo()`, `updateTodo()`, `deleteTodo()`
- Reads/writes `DATA_DIR/users.json` and `DATA_DIR/todos.json`

### `tests/`

Tests use `DATA_DIR=tests/fixtures` so the real `data/` directory is never touched during test runs.