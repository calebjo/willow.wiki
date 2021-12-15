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
| `id` | integer | not null, primary key |
| `poster_id` | integer | not null, indexed, foreign key |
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

## `searches`
| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key |
| `saver_id` | string | not null, indexed, foreign key|
| `property_id` | string | not null, indexed, foreign key|
| `for_sale` | string | not null, indexed, foreign key|
| `for_rent` | string | not null, indexed, foreign key|
| `sold` | string | not null, indexed, foreign key|
| `price_min` | string | not null, indexed, foreign key|
| `price_max` | string | not null, indexed, foreign key|
| `bedrooms` | string | not null, indexed, foreign key|
| `bathrooms` | string | not null, indexed, foreign key|
| `home_type` | string | not null, indexed, foreign key|
| `max_hoa` | string | not null, indexed, foreign key|
| `tours` | string | not null, indexed, foreign key|
| `parking_spots` | string | not null, indexed, foreign key|
| `square_feet` | string | not null, indexed, foreign key|
| `lot_size` | string | not null, indexed, foreign key|
| `year_built` | string | not null, indexed, foreign key|
| `has_basement` | string | not null, indexed, foreign key|
| `num_stories` | string | not null, indexed, foreign key|
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

## `saved_homes`
| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key |
| `saver_id` | string | not null, indexed, foreign key|
| `property_id` | string | not null, indexed, foreign key|
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

## `saved_searches`
| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key |
| `searcher_id` | string | not null, indexed, foreign key|
| `search_id` | string | not null, indexed, foreign key|
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |