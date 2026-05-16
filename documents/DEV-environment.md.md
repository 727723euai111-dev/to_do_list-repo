# Environment Variables

## Variables

|Variable|Default|Required in Production|Description|
|---|---|---|---|
|`AUTH_SECRET`|`dev-secret-change-me`|**Yes**|HMAC-SHA256 key used to sign session tokens. Must be a long, random string in production.|
|`DATA_DIR`|`<cwd>/data`|No|Path to the directory containing `users.json` and `todos.json`. Overridden by tests to `tests/fixtures`.|

## Setup

Create a `.env.local` file in the project root (Next.js loads this automatically):

```
AUTH_SECRET=replace-with-a-long-random-string
```

`.env.local` is gitignored by default in Next.js projects — never commit secrets.

## Generating a Secure Secret

```bash
# macOS / Linux
openssl rand -base64 48

# Node.js
node -e "console.log(require('crypto').randomBytes(48).toString('base64'))"
```

## Notes on AUTH_SECRET

- The default value `dev-secret-change-me` is intentionally weak — it is only safe for local development.
- Any session tokens signed with the dev secret are invalid after you rotate the secret, effectively logging out all users.
- There is no token revocation mechanism — if you need to invalidate all sessions, rotate `AUTH_SECRET`.

## DATA_DIR in Tests

Tests set `DATA_DIR=tests/fixtures` to isolate test reads/writes from real app data:

```bash
# Set inline for a single run
DATA_DIR=tests/fixtures npx jest

# Or configure in jest.config.js
process.env.DATA_DIR = "tests/fixtures";
```

This means you can run `npm test` safely at any time without affecting `data/todos.json`.