# Users API

Handlers imported from `./routes/user` expose user-listing endpoints.

## GET `/users`
- **Description**: Returns a list of users.
- **Handler**: `user.list`
- **Example**
```bash
curl -i http://localhost:$PORT/users
```

## GET `/users2`
- **Description**: Alternate user listing endpoint.
- **Handler**: `user.list2`
- **Example**
```bash
curl -i http://localhost:$PORT/users2
```

## GET `/users3`
- **Description**: Another user listing endpoint.
- **Handler**: `user.list3`
- **Example**
```bash
curl -i http://localhost:$PORT/users3
```

> Note: Exact response shape depends on the implementation in `routes/user.js`.