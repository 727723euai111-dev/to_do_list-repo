
# Unit Tests

## `tests/auth.test.ts`

Tests the `lib/auth.ts` module in isolation.

**Covers:**

- `signSession` and `verifySession` round-trip with a valid payload
- Rejection of tampered signatures
- Rejection of `undefined` and malformed tokens
- `login()` success with admin credentials — returns user with `role: "admin"`
- `login()` success with user credentials — returns user with `role: "user"`
- `login()` failure on wrong password — returns `null` or throws
- `login()` failure on unknown username — returns `null` or throws

**Environment:** Sets `DATA_DIR=tests/fixtures` to load test users without touching `data/`.

---

## `tests/storage.test.ts`

Tests the `lib/storage.ts` module against an isolated fixture directory.

**Covers:**

- `getUsers()` loads all users from the fixture file
- `findUser(username, password)` returns the matching user on valid credentials
- `findUser(username, password)` returns `null` on bad credentials
- `getUserById(id)` returns the user when found
- `getUserById(id)` returns `null` when not found
- `addTodo(title, ownerId)` creates a todo with `status: "todo"` and the correct `ownerId`
- `updateTodo(id, patch)` patches the title and status of an existing todo
- `updateTodo(id, patch)` returns `null` when the todo doesn't exist
- `deleteTodo(id)` removes the todo and returns `true`
- `deleteTodo(id)` returns `false` when the todo doesn't exist

**Environment:** Sets `DATA_DIR=tests/fixtures`. Fixture files are reset between test runs to prevent state leakage.

---

## `tests/access-control.test.ts`

Tests pure access-control rule functions — no HTTP, no cookies, no file I/O.

**Covers:**

- Admin user can access `/board` → allowed
- Regular user cannot access `/board` → denied
- Unauthenticated (no user) cannot access `/board` → denied
- Todo owner can mutate their own todo → allowed
- Non-owner regular user cannot mutate another user's todo → denied
- Admin can mutate any todo regardless of ownership → allowed
- Unauthenticated user cannot mutate any todo → denied

These tests validate the logic that is enforced in both `middleware.ts` and the API route handlers.