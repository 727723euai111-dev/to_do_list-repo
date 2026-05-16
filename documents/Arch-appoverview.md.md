
# App Overview

## What It Is

A simple full-stack Todo application built with **Next.js 14 (App Router)**. It is entirely self-contained — no external database, no third-party auth provider. Everything runs from a single `npm run dev`.

## What It Does

- Authenticates users with a signed HMAC session cookie stored as `HttpOnly`.
- Enforces role-based access: **admin** users see a Kanban board across all todos; **normal users** see only their own todo list.
- Persists users and todos to local JSON files under `data/`.
- Exposes a REST API for todo CRUD operations.
- Protects routes via `middleware.ts` and per-page server-side guards.

## Pages

|Route|Access|Description|
|---|---|---|
|`/login`|Public (redirects if signed in)|Login form|
|`/todos`|All authenticated users|Personal todo list|
|`/board`|Admin only|Kanban board: To Do / In Progress / Done|

## Core Modules

|Module|Location|Responsibility|
|---|---|---|
|Auth|`lib/auth.ts`|HMAC session signing, token verification, `getCurrentUser`|
|Storage|`lib/storage.ts`|JSON file read/write helpers for users and todos|
|Middleware|`middleware.ts`|Route protection and role enforcement on every request|
|API routes|`app/api/`|REST endpoints for login, logout, me, and todos CRUD|

## Key Design Decisions

- **No database.** Storage is plain JSON files — appropriate for local/dev use; not concurrency-safe for multi-instance production.
- **No third-party auth.** Sessions are HMAC-SHA256 signed blobs, not JWTs. Simple and dependency-free.
- **No UI framework.** Plain CSS only, keeping the frontend trivial so the focus stays on the backend logic.
- **Passwords are plaintext** in `data/users.json` by design (the spec seeds `12345` / `password`). A real deployment must hash with `bcrypt` or `argon2`.