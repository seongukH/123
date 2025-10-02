# API Reference Index

This project exposes an Express application with the following public HTTP routes:

- `GET /` — Home page (handled by `routes.index`)
- `GET /login` — Login page (handled by `routes.login`)
- `GET /users` — List users (handled by `user.list`)
- `GET /users2` — Alternate user list (handled by `user.list2`)
- `GET /users3` — Another user list (handled by `user.list3`)

See detailed documentation files for each route group:

- [`App (Express configuration)`](./app.md)
- [`Routes`](./routes.md)
- [`Users`](./users.md)