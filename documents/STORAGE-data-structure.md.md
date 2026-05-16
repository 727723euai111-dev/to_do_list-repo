
# Data Structures

## User

Stored in `data/users.json` as an array.

```ts
type User = {
  id: string;
  username: string;
  password: string;   // plaintext — see security notes
  role: "admin" | "user";
};
```

**Example `data/users.json`:**

```json
[
  {
    "id": "1",
    "username": "sivasakthi",
    "password": "12345",
    "role": "admin"
  },
  {
    "id": "2",
    "username": "user",
    "password": "password",
    "role": "user"
  }
]
```

## Todo

Stored in `data/todos.json` as an array.

```ts
type Todo = {
  id: string;
  title: string;
  status: "todo" | "in_progress" | "done";
  ownerId: string;   // references User.id
};
```

**Example `data/todos.json`:**

```json
[
  {
    "id": "a1b2c3",
    "title": "Write documentation",
    "status": "in_progress",
    "ownerId": "1"
  },
  {
    "id": "d4e5f6",
    "title": "Buy groceries",
    "status": "todo",
    "ownerId": "2"
  }
]
```

## Session Token Payload

The payload embedded in the session cookie (before signing):

```ts
type SessionPayload = {
  id: string;
  username: string;
  role: "admin" | "user";
};
```

Passwords are **never** included in the session token.

## Status Values

|Value|Display Label|Board Column|
|---|---|---|
|`"todo"`|To Do|Column 1|
|`"in_progress"`|In Progress|Column 2|
|`"done"`|Done|Column 3|