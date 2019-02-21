## `users`

| **column name**   | **type** | **details**               |
|-------------------|----------|---------------------------|
| `id`              | integer  | not null, primary key     |
| `firstname`       | string   | not null                  |
| `lastname`        | string   | not null                  |
| `email`           | string   | not null, indexed, unique |
| `session_token`   | string   | not null, indexed, unique |
| `password_digest` | string   | not null                  |

