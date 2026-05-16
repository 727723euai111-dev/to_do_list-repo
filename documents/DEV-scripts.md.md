# Scripts

All scripts are defined in `package.json` and run with `npm run <script>`.

|Script|Command|Description|
|---|---|---|
|`dev`|`next dev`|Start Next.js development server with hot reload on port 3000|
|`build`|`next build`|Compile production build|
|`start`|`next start`|Run the compiled production build|
|`test`|`jest`|Run all Jest tests|
|`lint`|`next lint`|Run Next.js ESLint rules|

## Usage Examples

```bash
# Development
npm run dev

# Production
npm run build
npm start

# Tests
npm test

# Single test file
npx jest tests/auth.test.ts

# Tests with coverage report
npm test -- --coverage

# Lint
npm run lint
```

## Notes

- `npm run dev` uses Turbopack (Next.js 14 default) for fast local compilation.
- `npm run build` performs a full TypeScript compilation and static analysis. Fix any type or lint errors before deploying.
- `npm test` sets `DATA_DIR=tests/fixtures` via `jest.config.js` (or the test files themselves) so tests never write to `data/`.