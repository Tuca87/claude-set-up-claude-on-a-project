# Notes

## CLAUDE.md: what's in, what's out

**In:** a one-line description, the everyday commands (plus how to run a single test file or filter by name, which isn't obvious from `package.json`), and conventions Claude would otherwise get wrong: CommonJS only (ESLint uses `sourceType: "script"`, so `import` fails lint), `node:test` + `supertest` instead of Jest, data access only through `db/store.js`, and errors as JSON `{ error }`. The architecture section covers things that take several files to work out: `server.js` exports `app` and only listens when run directly, which is how the tests work; there's one router per resource; and the in-memory store is shared by all tests in a run.

**Left out:** a file-by-file listing (Claude can see the tree), generic advice like "write good tests", the README's course instructions (one-off tasks, not rules for working on the code), and any real config values or secrets.

## Permission rules

- **allow:** `npm test`, `npm run lint`, `node --test`. They're safe and read-only, and they run constantly, so a prompt every time adds nothing.
- **ask:** `git push`. It's outward-facing, so I want to confirm each one.
- **deny:** reading, editing or overwriting `.env`; reading the other files that can hold real secrets (`.env.local`, `.env.*.local`, `.env.production`); force-push (`--force`, `--force-with-lease`, `-f`), whether the flag comes right after `git push` or after the remote and branch (`git push origin main --force`); and `git reset --hard`. I listed the secret files one by one instead of using `.env.*`, so `.env.example` (sample config, no secrets) stays readable.

Without the `.env` deny rule, Claude could read real secrets (e.g. a `DATABASE_URL` with a password) into the conversation, where they could end up in output, logs, or a commit. Without the force-push and hard-reset rules, a single mistaken command could overwrite remote history or wipe uncommitted work, and neither is easy to undo.

## Verification

Claude Code is installed and signed in (`claude --version` → 2.1.353). Every command in `CLAUDE.md` was run against the real project: `npm test` (4/4 pass), a single file, `--test-name-pattern`, and `npm run lint` (clean).

Confirmed in a fresh `claude` session started in the project folder:

- `/memory` opened the project's `./CLAUDE.md`. Before that, I deleted a stray `CLAUDE.md` in the parent folder, which described a different project and was also being loaded.
- `/permissions` listed every rule from `.claude/settings.json`: allow (`npm test`, `npm run lint`, `node --test`), ask (`git push`), and deny (the `.env` reads and edits, force-push, `git reset --hard`).
