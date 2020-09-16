## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `GET /api/users/` - returns the user information
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `servers`

* `GET /api/servers` - returns servers for a logged in user
* `POST /api/servers` - creates a server
* `PATCH /api/servers/:id` - edits a server's name
* `DELETE /api/servers/:id` - deletes a server

### `channels`

* `GET /api/channels` - returns channels for a server
* `POST /api/channels` - creates a channel
* `PATCH /api/channels/:id` - edits a channel's name
* `DELETE /api/channels/:id` - deletes a channel

### `messages`

* `GET /api/messages` - returns messages for a channel
* `POST /api/messages` - posts a message
* `PATCH /api/messages/:id` - edits a message's body
* `DELETE /api/messages/:id` - deletes a message