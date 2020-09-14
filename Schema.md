### `users`

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `avatar`          | string    | not null                  |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

### `servers`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `name`        | string    | not null, indexed     |
| `icon`        | string    | not null              |
| `owner_id`    | integer   | not null, indexed     |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |

### `channels`

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `name`       | string    | not null, indexed     |
| `server_id`  | integer   | not null, indexed     |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

### `messages`

| column name        | data type | details               |
|--------------------|-----------|-----------------------|
| `id`               | integer   | not null, primary key |
| `body`             | text      | not null              |
| `author_id`        | integer   | not null, indexed     |
| `messageable_id`   | integer   | not null, indexed     |
| `messageable_type` | string    | not null              |
| `created_at`       | datetime  | not null              |
| `updated_at`       | datetime  | not null              |

### `memberships`
| column name	  | data type |	details               |
|-----------------|-----------|-----------------------|
| `id`         	  | integer   |	not null, primary key |
| `user_id`	  | integer   |	not null, index       |
| `joinable_id`	  | integer   |	not null, index       |
| `joinable_type` | string    |	not null              |
| `created_at`	  | datetime  |	not null              |
| `updated_at`	  | datetime  |	not null              |