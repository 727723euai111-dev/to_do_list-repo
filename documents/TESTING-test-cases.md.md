# Test Cases

Full list of test cases across all three test files.

---

## Auth (`tests/auth.test.ts`)

|#|Description|Expected|
|---|---|---|
|1|Round-trip valid payload through `signSession` → `verifySession`|Returns original payload|
|2|`verifySession` with tampered signature|Returns `null`|
|3|`verifySession` with `undefined` token|Returns `null`|
|4|`verifySession` with malformed token (no dot separator)|Returns `null`|
|5|`login("sivasakthi", "12345")`|Returns user with `role: "admin"`|
|6|`login("user", "password")`|Returns user with `role: "user"`|
|7|`login("user", "wrongpassword")`|Returns `null` / error|
|8|`login("unknown", "anything")`|Returns `null` / error|

---

## Storage (`tests/storage.test.ts`)

|#|Description|Expected|
|---|---|---|
|1|`getUsers()` with fixture data|Returns array of all seeded users|
|2|`findUser("sivasakthi", "12345")`|Returns matching user object|
|3|`findUser("user", "wrongpassword")`|Returns `null`|
|4|`getUserById("1")`|Returns user with id `"1"`|
|5|`getUserById("nonexistent")`|Returns `null`|
|6|`addTodo("New task", "1")`|Creates todo with `status: "todo"` and `ownerId: "1"`|
|7|`updateTodo(id, { title: "Updated", status: "done" })`|Returns updated todo|
|8|`updateTodo("nonexistent", { title: "X" })`|Returns `null`|
|9|`deleteTodo(id)` with existing todo|Removes todo, returns `true`|
|10|`deleteTodo("nonexistent")`|Returns `false`|

---

## Access Control (`tests/access-control.test.ts`)

|#|Description|Expected|
|---|---|---|
|1|Admin user accessing board|Allowed|
|2|Regular user accessing board|Denied|
|3|Unauthenticated (no user) accessing board|Denied|
|4|Todo owner mutating own todo|Allowed|
|5|Regular user mutating another user's todo|Denied (403)|
|6|Admin mutating a todo owned by another user|Allowed|
|7|Unauthenticated user attempting any todo mutation|Denied (401)|

---

## Manual QA Checklist

These cases are not automated but should be verified manually before any release:

1. Start dev server → visit `/` → confirms redirect to `/login`
2. Log in as `user` / `password` → lands on `/todos` → add, toggle, delete a todo
3. Manually visit `/board` as `user` → redirected to `/todos?error=forbidden`
4. Log out → log in as `sivasakthi` / `12345` → lands on `/board` → move a card between columns
5. Verify `data/todos.json` reflects board changes
6. `curl -X POST http://localhost:3000/api/todos` without cookie → returns `401`