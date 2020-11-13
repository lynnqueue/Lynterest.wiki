# Postgres Database Schema

## `users`
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `age`             | integer   | not null                  |
| `username`        | string    | not null, indexed, unique |
| `email`           | stirng    | not null, indexed, unique |
| `password_digest` | stirng    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `pins`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `body`        | string    | not null                       |
| `creator_id`  | integer   | not null, indexed, foreign key |
| `pinner_id`   | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
* `creator_id` references `users`
* `pinner_id` references `users`
* index on `creator_id`
* index on `pinner_id`

## `boards`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `user_id`     | integer   | not null, indexed, foreign key |
| `pin_id`      | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
* `user_id` references `users`
* `pin_id` references `pins`
* index on `user_id`
* index on `pin_id`