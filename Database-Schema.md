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
| `user_id` | integer | not null, indexed, foreign_key |
| `for_sale` | boolean |  |
| `for_rent` | boolean |  |
| `sold` | boolean |  |
| `price_min` | integer |  |
| `price_max` | integer |  |
| `bedrooms` | integer |  |
| `bathrooms` | integer |  |
| `home_type` | string |  |
| `max_hoa` | integer |  |
| `parking_spots` | integer |  |
| `square_feet` | integer |  |
| `lot_size` | integer |  |
| `year_built` | integer |  |
| `has_basement` | boolean |  |
| `num_stories` | integer |  |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* `user_id` references `users`
* index on `user_id`
* `belongs_to user`
* **Searches correspond to the filters in state when a search is saved.**
* _NOTE: In general, saved searches can have many null columns because searches can be broad._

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