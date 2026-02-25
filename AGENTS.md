# AGENTS.md

## Cursor Cloud specific instructions

This is a minimal Express 3.x application using Jade (now Pug) templates.

### Running the app

- Start: `PORT=3000 node app.js`
- The `PORT` env var is **required** (the app reads `process.env.PORT` without a default).

### Routes

| Route | Handler |
|-------|---------|
| `GET /` | `routes/index.js` → `exports.index` |
| `GET /login` | `routes/index.js` → `exports.login` |
| `GET /users` | `routes/user.js` → `exports.list` |
| `GET /users2` | `routes/user.js` → `exports.list2` |
| `GET /users3` | `routes/user.js` → `exports.list3` |

### Gotchas

- Express 3.x is used — middleware like `bodyParser`, `favicon`, `logger`, `methodOverride` are bundled in Express. Do **not** upgrade to Express 4.x without refactoring `app.js`.
- Jade 1.11.0 is pinned (Jade was renamed to Pug). Do not replace with `pug` without updating view engine config.
- No linter, no test framework, and no build step are configured in this project.
- Deprecation warnings at startup (e.g., `multipart`, `methodOverride`, `limit`) are expected and harmless.
