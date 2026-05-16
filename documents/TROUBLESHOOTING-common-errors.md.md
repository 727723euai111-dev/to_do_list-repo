# Common Errors

## Auth / Login

### "Invalid credentials" on correct password

- Ensure `data/users.json` exists and contains the seeded users.
- Passwords are stored in plaintext — check for accidental whitespace or encoding issues in the JSON file.
- If you edited `users.json` manually, validate it with `node -e "JSON.parse(require('fs').readFileSync('data/users.json','utf8'))"`.

### Session cookie not being set

- Ensure the app is running on `http://localhost:3000` (not a different port) — `SameSite=Lax` cookies behave differently across origins.
- Check browser dev tools → Application → Cookies for the `session` key.
- Confirm `AUTH_SECRET` is set correctly in `.env.local` (or using the default for dev).

### Redirected to `/login` immediately after logging in

- The session cookie may have been set with an incorrect `Max-Age` or `Path`. Check the `Set-Cookie` header in the Network tab.
- If you rotated `AUTH_SECRET`, old cookies are now invalid. Clear cookies and log in again.

---

## Routing / Access

### `/board` redirects to `/todos?error=forbidden` for admin user

- Verify the `role` field in `data/users.json` is `"admin"` (not `"Admin"` — case-sensitive).
- Log out and back in to refresh the session token with the correct role.

### Stuck in redirect loop on `/login`

- Clear all cookies for `localhost:3000` and hard-reload.
- Check `middleware.ts` matcher config — ensure `/login` is in the matched paths and the redirect logic handles the already-authenticated case correctly.

---

## Storage / Data

### `data/todos.json` not found error on startup

- Create an empty array file: `echo "[]" > data/todos.json`
- Ensure the `data/` directory exists at the project root.

### Changes to todos not persisting

- Check file system write permissions on the `data/` directory.
- Remember that file storage is not concurrency-safe — simultaneous requests can overwrite each other's writes.

---

## Tests

### Tests are modifying `data/todos.json`

- `DATA_DIR` is not being set to `tests/fixtures`. Check `jest.config.js` and confirm the env var is applied before storage module is imported.
- Each test file should set `process.env.DATA_DIR = "tests/fixtures"` at the top, before any imports from `lib/storage`.

### `ts-jest` errors / TypeScript compilation failures in tests

- Run `npm install` to ensure all dev dependencies including `ts-jest` are installed.
- Check `tsconfig.json` for `"moduleResolution"` — it should be `"bundler"` or `"node16"` compatible with ts-jest.

---

## Build

### `npm run build` fails with type errors

- Run `npm run lint` first to catch ESLint issues separately.
- Type errors in `app/` and `lib/` must be resolved before `next build` succeeds. Check the error output for the file and line number.

### Port 3000 already in use

```bash
# Find and kill the process using port 3000
lsof -ti:3000 | xargs kill -9

# Or start on a different port
npm run dev -- -p 3001
```