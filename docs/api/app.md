# Express App (`app.js`)

This file configures and starts the Express server.

## Configuration
- `app.set('port', process.env.PORT)` — The server port is provided by the `PORT` environment variable.
- `app.set('views', __dirname + '/views')` — Directory for templates.
- `app.set('view engine', 'jade')` — View engine (Jade/Pug).

## Middleware
Order of middleware registration:
1. `express.favicon()`
2. `express.logger('dev')`
3. `express.bodyParser()`
4. `express.methodOverride()`
5. `app.router`
6. `express.static(path.join(__dirname, 'public'))`

In development environment (`app.get('env') === 'development'`):
- `express.errorHandler()` is enabled.

## Routes
- `GET /` handled by `routes.index`
- `GET /login` handled by `routes.login`
- `GET /users` handled by `user.list`
- `GET /users2` handled by `user.list2`
- `GET /users3` handled by `user.list3`

## Server Startup
```bash
PORT=3000 node app.js
```
The server logs: `Express server listening on port <PORT>`

## Usage Examples
```bash
# Home
curl -i http://localhost:$PORT/

# Login
curl -i http://localhost:$PORT/login

# Users
curl -i http://localhost:$PORT/users
curl -i http://localhost:$PORT/users2
curl -i http://localhost:$PORT/users3
```