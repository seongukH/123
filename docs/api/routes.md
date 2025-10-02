# Routes

Handlers imported from `./routes` are used for general pages.

## GET `/`
- **Description**: Render or return the home page.
- **Handler**: `routes.index`
- **Example**
```bash
curl -i http://localhost:$PORT/
```

## GET `/login`
- **Description**: Render or return the login page.
- **Handler**: `routes.login`
- **Example**
```bash
curl -i http://localhost:$PORT/login
```

> Note: Actual response formats depend on the implementation in `routes/index.js` or similar.