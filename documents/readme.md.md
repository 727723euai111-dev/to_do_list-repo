# Todo App — Documentation

A full-stack Todo application built with **Next.js 14 (App Router)**, featuring HMAC-signed session auth, role-based access control, JSON file storage, and a Jest test suite.

---

## Quick Links

|Section|Description|
|---|---|
|[Architecture](https://claude.ai/chat/ARCHITECTURE/app-overview.md)|App overview, folder structure, request flow|
|[Features](https://claude.ai/chat/FEATURES/authentication.md)|Auth, RBAC, Todo management|
|[API](https://claude.ai/chat/API/auth-api.md)|Auth and Todo endpoint reference|
|[Storage](https://claude.ai/chat/STORAGE/json-storage.md)|JSON file storage and data structures|
|[Testing](https://claude.ai/chat/TESTING/test-strategy.md)|Test strategy, unit tests, test cases|
|[Dev Setup](https://claude.ai/chat/DEV/local-setup.md)|Local setup, scripts, environment variables|
|[Troubleshooting](https://claude.ai/chat/TROUBLESHOOTING/common-errors.md)|Common errors and fixes|

---

## Seed Credentials

|Username|Password|Role|
|---|---|---|
|`sivasakthi`|`12345`|admin|
|`user`|`password`|user|

---

## Tech Stack

- **Next.js 14** — App Router, server components, route handlers
- **React 18** + **TypeScript**
- **Jest** + **ts-jest** — testing
- Plain CSS — no UI framework

---

## Getting Started

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000/) — you will be redirected to `/login`.

See [DEV/local-setup.md](https://claude.ai/chat/DEV/local-setup.md) for full setup instructions.