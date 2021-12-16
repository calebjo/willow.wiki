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
* `has_many uploaded_homes`
* `has_many saved_homes`
* `has_many saved_searches`

## `properties`
| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key |
| `user_id` | integer | not null, indexed, foreign key |
| `address` | string | not null, indexed, unique |
| `price` | integer | not null |
| `bedrooms` | integer | not null |
| `bathrooms` | integer | not null |
| `square_feet` | integer | not null |
| `lot_size` | integer | not null |
| `year_built` | integer | not null |
| `type` | string | not null |
| `has_basement` | boolean | not null |
| `num_stories` | integer | not null |
| `parking_spots` | integer | not null |
| `heating` | string | not null |
| `cooling` | string | not null |
| `hoa_fee` | integer | not null |
| `for_sale` | boolean | not null |
| `for_rent` | boolean | not null |
| `agent_listing` | boolean | not null |
| `description` | string | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* `user_id` references `users`
* index on `user_id`
* index on `address, unique: true`
* `has_many saves`
* `belongs_to user`

## `searches`
| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key |
| `user_id` | string | not null, indexed, foreign_key |
| `for_sale` | boolean | not null |
| `for_rent` | boolean | not null |
| `sold` | boolean | not null |
| `price_min` | integer | not null |
| `price_max` | integer | not null |
| `bedrooms` | integer | not null |
| `bathrooms` | integer | not null |
| `home_type` | string | not null |
| `max_hoa` | integer | not null |
| `parking_spots` | integer | not null |
| `square_feet` | integer | not null |
| `lot_size` | integer | not null |
| `year_built` | integer | not null |
| `has_basement` | boolean | not null |
| `num_stories` | integer | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* `user_id` references `users`
* index on `user_id`
* `belongs_to user`

## `saved_homes`
| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key |
| `user_id` | string | not null, indexed, foreign key|
| `property_id` | string | not null, indexed, foreign key|
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* `user_id` references `users`
* index on `user_id`
* `property_id` references `properties`
* index on `property_id`
* index on `[:user_id, :property_id], unique: true`
* `belongs_to user`
* `belongs_to property`

## `saved_searches`
| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key |
| `user_id` | string | not null, indexed, foreign key|
| `search_id` | string | not null, indexed, foreign key|
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* `user_id` references `users`
* index on `user_id`
* `search_id` references `searches`
* index on `search_id`
* index on `[:user_id, :search_id], unique: true`
* `belongs_to user`
* `belongs_to search`