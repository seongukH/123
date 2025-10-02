# Getting Started

This app is an Express server. Ensure Node.js is installed.

## Installation
```bash
npm install
```

## Configuration
- Set the port via the environment variable `PORT`.
- Views are expected under `./views` and the engine is set to `jade`.

## Running
```bash
PORT=3000 node app.js
```

## Verifying
- Home: `curl -i http://localhost:3000/`
- Login: `curl -i http://localhost:3000/login`
- Users: `curl -i http://localhost:3000/users`

> Note: Handlers are defined in `./routes` and `./routes/user` modules.