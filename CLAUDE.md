# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Small Express REST API (users + health check) used as the starter project for the Claude Code course. The course tasks are about configuring Claude (`CLAUDE.md`, `.claude/settings.json`, `NOTES.md`), not changing the app code, unless explicitly asked.

## Commands

```bash
npm install
npm run dev                              # API on http://localhost:3000 (node --watch, restarts on change)
npm test                                 # node:test runner, all tests
node --test tests/users.test.js          # single test file
node --test --test-name-pattern="404"    # tests whose name matches a pattern
npm run lint                             # ESLint (eslint:recommended)
```

CI (`.github/workflows/ci.yml`) runs `npm run lint` then `npm test` on Node 22 for every push and PR; both must pass.

## Conventions

- CommonJS only (`require` / `module.exports`); ESLint is set to `sourceType: "script"`, so `import` / `export` will fail lint.
- Tests use the built-in `node:test` + `node:assert` with `supertest`, not Jest or Mocha.
- Routes never touch data directly; all reads and writes go through functions exported from `db/store.js`.
- Errors are returned as JSON `{ error: "<message>" }` with the matching status code (400 for validation, 404 for not found).
- Do not read or edit `.env`; config samples live in `.env.example`.

## Architecture

- `server.js` builds the Express app, mounts each router under its path (`/users`, `/health`), and exports `app`. It only calls `listen()` when run directly (`require.main === module`), so tests import `app` and drive it via `supertest` without opening a port.
- `routes/` holds one `express.Router` per resource; a new resource means a new file here plus an `app.use(...)` line in `server.js`.
- `db/store.js` is an in-memory array with a module-level `nextId` counter. State is not persisted and is shared across all tests in the same process, so tests must not assume a fixed user count or IDs created by other tests.
- `PORT` env var overrides the default port 3000.
