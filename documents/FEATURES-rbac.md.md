# Role-Based Access Control (RBAC)

## Roles

There are two roles in the system:

|Role|Value|Description|
|---|---|---|
|Admin|`"admin"`|Full access — can view all todos, access the board, mutate any todo|
|User|`"user"`|Restricted access — sees only own todos, cannot access `/board`|

Roles are stored in `data/users.json` alongside credentials and are embedded in the session token payload.

## Route Protection

Route protection is enforced in two places:

### 1. `middleware.ts` (first line of defence)

Runs before every request to `/`, `/login`, `/todos/*`, `/board/*`:

|Condition|Action|
|---|---|
|No session cookie or invalid signature|Redirect to `/login`|
|Valid session + role `user` + path `/board/*`|Redirect to `/todos?error=forbidden`|
|Valid session + hitting `/login`|Redirect to role home page|
|Valid session + authorized path|Continue|

### 2. Server-side page guards (second line of defence)

Each protected page calls `getCurrentUser()` server-side and re-validates access. This ensures protection even if `middleware.ts` is bypassed or misconfigured.

## API-Level Enforcement

Todo API endpoints enforce ownership and role rules independently of the middleware:

|Operation|Who Can Do It|
|---|---|
|`GET /api/todos`|Any authenticated user (admin sees all, user sees own)|
|`POST /api/todos`|Any authenticated user|
|`PATCH /api/todos/:id`|Owner **or** admin|
|`DELETE /api/todos/:id`|Owner **or** admin|

Violations return `403 Forbidden`.

## Seeded Users

|Username|Password|Role|
|---|---|---|
|`sivasakthi`|`12345`|`admin`|
|`user`|`password`|`user`|

## Landing Pages After Login

- Admin → `/board`
- User → `/todos`

## Error State

When a non-admin user attempts to access `/board`, they are redirected to:

```
/todos?error=forbidden
```

The todos page should display an appropriate error message when this query parameter is present.