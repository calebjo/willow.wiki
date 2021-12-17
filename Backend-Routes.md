# Backend Routes

## HTML
* `GET /StaticPagesController#root`

## API Endpoints

### `users`
* `GET /api/properties/:property_id/users` - returns a user's uploaded properties
* `GET /api/saved_homes/:saved_home_id/users` - returns a user's saved homes
* `GET /api/saved_searches/:saved_search_id/users` - returns a user's saved searches
* `GET /api/users/:id` - returns a user's information for searches/profile
* `POST /api/users` - sign up a user

### `properties`
* `GET /api/properties` - returns properties
* `GET /api/properties/:id` - returns a property's information for searches
* `POST /api/properties` - create a property listing
* `PATCH api/properties/:id` - edit a property
* `DELETE api/properties/:id` - delete a property

### `searches`
* `GET /api/searches/:id` - returns a specific search
* `POST /api/searches` - create a search
* `DELETE api/searches/:id` - delete a search

### `saved_homes`
* `POST /api/saved_homes` - save a home
* `DELETE api/saved_homes/:id` - delete a saved home

### `saved_searches`
* `POST /api/saved_searches` - save a search
* `DELETE api/saved_searches/:id` - delete a saved search