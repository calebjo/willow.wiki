# Backend Routes

## HTML
* `GET /` - `StaticPagesController#root`

## API Endpoints

### `users`
* `GET /api/users/:id` - returns a user's information for searches/profile
* `PATCH /api/users/:id` - edit a user's account
* `POST /api/users` - sign up a user

### `properties`
* `GET /api/properties` - returns all properties (with restrictions based on map/filter)
* `GET /api/properties/:id` - returns a property's information for searches
* `POST /api/properties` - create a property listing
* `PATCH /api/properties/:id` - edit a property
* `DELETE /api/properties/:id` - delete a property

### `searches`
* `GET /api/searches/:id` - returns a specific search
* `POST /api/searches` - create a search
* `DELETE /api/searches/:id` - delete a search

### `saved_homes`
* `GET /api/saved_homes/:id` - returns a specific saved home
* `POST /api/saved_homes` - save a home
* `DELETE /api/saved_homes/:id` - delete a saved home

### `saved_searches`
* `GET /api/saved_searches/:id` - returns a specific saved search
* `POST /api/saved_searches` - save a search
* `DELETE /api/saved_searches/:id` - delete a saved search

### `session`
* `POST /api/session` - new session (log in)
* `DELETE /api/session` - delete session (log out)