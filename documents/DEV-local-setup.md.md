
# Local Setup

## Prerequisites

- **Node.js 18+** — check with `node --version`
- npm (bundled with Node.js)

## Install

```bash
npm install
```

## Run Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000/). You will be redirected to `/login`.

**Seed credentials:**

|Username|Password|Role|Lands on|
|---|---|---|---|
|`sivasakthi`|`12345`|admin|`/board`|
|`user`|`password`|user|`/todos`|

## Production Build

```bash
npm run build
npm start
```

## Environment Variables

Create a `.env.local` file in the project root:

```bash
AUTH_SECRET=replace-with-a-long-random-string
```

See [Environment](https://claude.ai/chat/environment.md) for all available variables.

## Running Tests

```bash
npm test
```

Tests use `DATA_DIR=tests/fixtures` and never touch `data/`. See [Test Strategy](https://claude.ai/TESTING/test-strategy.md).

## First-Time Checklist

1. `npm install` completes without errors
2. `npm run dev` starts on port 3000
3. `/login` loads in the browser
4. Log in as both seed users and verify their landing pages
5. `npm test` passes all cases