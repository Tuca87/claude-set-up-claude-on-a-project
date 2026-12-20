# Notes

## CLAUDE.md: what's in, what's out

**In:** a one-line description, the everyday commands (plus how to run a single test file or filter by name, which isn't obvious from `package.json`), and conventions Claude would otherwise get wrong: CommonJS only (ESLint uses `sourceType: "script"`, so `import` fails lint), `node:test` + `supertest` instead of Jest, data access only through `db/store.js`, and errors as JSON `{ error }`. The architecture section covers things that take several files to work out: `server.js` exports `app` and only listens when run directly, which is how the tests work; there's one router per resource; and the in-memory store is shared by all tests in a run.

**Left out:** a file-by-file listing (Claude can see the tree), generic advice like "write good tests", the README's course instructions (one-off tasks, not rules for working on the code), and any real config values or secrets.

## Permission rules

- **allow:** `npm test`, `npm run lint`, `node --test`. They're safe and read-only, and they run constantly, so a prompt every time adds nothing.
- **ask:** `git push`. It's outward-facing, so I want to confirm each one.
- **deny:** reading or editing `.env`, force-push (`--force` / `-f`), and `git reset --hard`.

Without the `.env` deny rule, Claude could read real secrets (e.g. a `DATABASE_URL` with a password) into the conversation, where they could end up in output, logs, or a commit. Without the force-push and hard-reset rules, a single mistaken command could overwrite remote history or wipe uncommitted work, and neither is easy to undo.

## Verification

Checklist:

- In a fresh session, `/memory` shows `CLAUDE.md` loaded.
- `/permissions` lists the allow / ask / deny rules above.
- Asking "How do I run the tests here?" gets an answer taken from `CLAUDE.md`.
