# JSON Storage

## Overview

All data is persisted to local JSON files in the `data/` directory. There is no database. The `lib/storage.ts` module provides all read/write helpers used by the API route handlers.

## Files

|File|Contents|
|---|---|
|`data/users.json`|Array of user objects (seeded, committed to repo)|
|`data/todos.json`|Array of todo objects (written at runtime)|

## Storage Module — `lib/storage.ts`

### User helpers

```ts
getUsers(): User[]
// Returns all users from data/users.json

findUser(username: string, password: string): User | null
// Returns matching user or null on bad credentials

getUserById(id: string): User | null
// Returns user by ID or null
```

### Todo helpers

```ts
getTodos(): Todo[]
// Returns all todos from data/todos.json

getTodoById(id: string): Todo | null
// Returns a single todo or null

addTodo(title: string, ownerId: string): Todo
// Creates a new todo with status "todo", persists to file, returns the created todo

updateTodo(id: string, patch: Partial<Pick<Todo, "title" | "status">>): Todo | null
// Applies patch to matching todo, persists to file, returns updated todo or null if not found

deleteTodo(id: string): boolean
// Removes todo by ID, persists to file, returns true if deleted or false if not found
```

## DATA_DIR

The storage module reads/writes from the directory specified by the `DATA_DIR` environment variable, defaulting to `<cwd>/data`.

```ts
const DATA_DIR = process.env.DATA_DIR ?? path.join(process.cwd(), "data");
```

Tests override this to `tests/fixtures` so the real data is never touched:

```bash
DATA_DIR=tests/fixtures npx jest
```

## Concurrency Warning

File-based storage uses synchronous reads and writes. It is **not safe for concurrent access** — simultaneous writes can corrupt data. This is fine for local development and single-instance testing but is not suitable for multi-instance or production deployments.