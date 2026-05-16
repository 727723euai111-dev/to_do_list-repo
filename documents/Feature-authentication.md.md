# Authentication

## Overview

Authentication is handled entirely by Next.js API routes. There is no external auth provider. Sessions are represented as HMAC-signed tokens stored in an `HttpOnly` cookie.

## Session Token Format

```
base64url(payload) . base64url(HMAC-SHA256(payload, AUTH_SECRET))
```

The payload is a JSON object containing `{ id, username, role }`. The signature ensures the token cannot be forged or tampered with without knowledge of `AUTH_SECRET`.

This is intentionally minimal — it is not a full JWT. For production systems, consider `jose` or `next-auth`.

## Cookie Properties

|Property|Value|
|---|---|
|Name|`session`|
|HttpOnly|Yes — inaccessible to JavaScript|
|SameSite|`Lax`|
|Max-Age|7 days (604,800 seconds)|

## Login

`POST /api/login` with `{ username, password }`:

1. Looks up the user in `data/users.json`.
2. Compares the password (plaintext — see [Security Notes](https://claude.ai/chat/20db6d3a-1472-4b65-bf19-5926e86e800b#security-notes)).
3. On success, signs a session payload and sets the `session` cookie.
4. Returns `200 { user: { id, username, role } }`.
5. On failure, returns `401 { error: "Invalid credentials" }`.

## Logout

`POST /api/logout` clears the `session` cookie by setting `Max-Age=0` and returns `200 { ok: true }`.

## `getCurrentUser`

`lib/auth.ts` exports `getCurrentUser(request)`, used inside API route handlers and server components to retrieve the authenticated user:

```ts
const user = await getCurrentUser(request);
if (!user) return new Response("Unauthorized", { status: 401 });
```

## Security Notes

- **Passwords are stored in plaintext.** This is intentional for this demo (the spec seeds `12345` / `password`). A real deployment must use `bcrypt` or `argon2`.
- **`AUTH_SECRET` defaults to `dev-secret-change-me`.** Always override this in production via `.env.local`.
- The session token is not a standard JWT. It has no expiry claim in the payload — expiry is enforced only by the cookie's `Max-Age`.

## Environment Variable

|Variable|Default|Description|
|---|---|---|
|`AUTH_SECRET`|`dev-secret-change-me`|HMAC signing key. **Must be changed in production.**|

Set in `.env.local`:

```
AUTH_SECRET=replace-with-a-long-random-string
```