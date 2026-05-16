
# Test Strategy

## Philosophy

Tests focus on the three core concerns of the app in isolation:

- **Auth correctness** — tokens are signed and verified properly; login accepts valid credentials and rejects invalid ones.
- **Storage correctness** — JSON CRUD operations behave as expected against fixture data.
- **Access control correctness** — role and ownership rules are pure logic functions, tested without HTTP overhead.

No DOM, no browser, no network — all tests run under Node.js only.

## Tooling

|Tool|Purpose|
|---|---|
|**Jest**|Test runner|
|**ts-jest**|TypeScript support in Jest|
|**Node.js test environment**|No jsdom needed|

Configuration lives in `jest.config.js`.

## Test Isolation

Tests never touch the real `data/` directory. The `DATA_DIR` environment variable is set to `tests/fixtures` in storage and auth tests, so reads/writes go to isolated fixture files.

## Running Tests

Run all tests:

```bash
npm test
```

Run a single file:

```bash
npx jest tests/auth.test.ts
npx jest tests/storage.test.ts
npx jest tests/access-control.test.ts
```

Run with coverage:

```bash
npm test -- --coverage
```

## Test Files

|File|What it covers|
|---|---|
|`tests/auth.test.ts`|Token signing/verification, login success and failure|
|`tests/storage.test.ts`|JSON CRUD against fixture data|
|`tests/access-control.test.ts`|Pure rule checks for board and todo access|

See [Unit Tests](https://claude.ai/chat/unit-tests.md) for module-level details and [Test Cases](https://claude.ai/chat/test-cases.md) for the full list of cases.