# Database Schema

## `users`

| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key |
| `email` | string | not null, indexed, unique |
| `screen_name` | string | not null, indexed, unique |
| `name` | string | not null, indexed |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* index on `screen_name, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_many saved_homes`
* `has_many saved_searches`

## `properties`
| column name | data type | details |
|---|---|---|
| `id` |   |   |
| `address` |   |   |
| `price` |   |   |
| `bedrooms` |   |   |
| `bathrooms` |   |   |
| `square_feet` |   |   |
| `year_built` |   |   |
| `longitude` |   |   |
| `latitude` |   |   |
| `for_sale` |   |   |
| `for_rent` |   |   |
| `created_at` |   |   |
| `updated_at` |   |   |