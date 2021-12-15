# Database Schema

## `users`

| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key |
| email | string | not null, indexed, unique |
| name | string | not null, indexed |
| screen_name | string | not null, indexed, unique |
| password_digest |   |   |
| session_token |   |   |
| created_at |   |   |
| updated_at |   |   |