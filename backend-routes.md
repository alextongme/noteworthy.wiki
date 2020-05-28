## HTML
* `GET / StaticPagesController#root`

## API Endpoints
### `users`
* `GET api/users` - returns user info of currently logged in user
* `POST api/users` - sign up for new user

### `session`
* `POST api/session` - log in
* `DELETE api/session` - log out

### `tags`
* `GET api/tags` - returns tags for logged in user
* `POST api/tags` - creates new tag for logged in user
* `PATCH api/tags/:id` - updates existing tag for logged in user
* `DELETE api/tags/:id` - deletes existing tag for logged in user

### `notebooks`
* `GET api/notebooks` - returns all notebook info for logged in user
* `GET api/notebooks/:id` - returns specific notebook info for logged in user
* `POST api/notebooks` - creates new notebook for logged in user
* `PATCH api/notebooks/:id` - updates existing notebook for logged in user
* `DELETE api/notebooks/:id` - deletes existing notebook for logged in user

### `notes`
* `GET api/notes` - returns all notes for logged in user
* `GET api/notes/:id` - returns specific note for logged in user
* `POST api/notes` - creates new note for logged in user
* `PATCH api/notes/:id` - updates existing note for logged in user
* `DELETE api/notes/:id` - deletes existing note for logged in user