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

### `user_notebooks`
* `GET api/userNotebooks` - returns all notebook foreign keys info for logged in user
* `POST api/userNotebooks` - creates new user-notebook foreign key relationship
* `PATCH api/userNotebooks/:id` - updates user-notebook foreign key relationship
* `DELETE api/userNotebooks/:id` - deletes user-notebook relationship

### `notebooks`
* `GET api/notebooks` - returns all notebook info for logged in user
* `GET api/notebooks/:id` - returns specific notebook info for logged in user
* `POST api/notebooks` - creates new notebook for logged in user
* `PATCH api/notebooks/:id` - updates existing notebook for logged in user
* `DELETE api/notebooks/:id` - deletes existing notebook for logged in user

### `notebook_notes`
* `GET api/notebookNotes` - returns all notebook-note foreign keys info
* `POST api/notebookNotes` - creates new notebook-note foreign key relationship
* `PATCH api/notebookNotes/:id` - updates notebook-note foreign key relationship
* `DELETE api/notebookNotes/:id` - deletes notebook-note relationship

### `user_notes`
* `GET api/userNotes` - returns all note foreign keys info for logged in user
* `POST api/userNotes` - creates new user-note foreign key relationship
* `PATCH api/userNotes/:id` - updates user-note foreign key relationship
* `DELETE api/userNotes/:id` - deletes user-note relationship

### `notes`
* `GET api/notes` - returns all notes for logged in user
* `GET api/notes/:id` - returns specific note for logged in user
* `POST api/notes` - creates new note for logged in user
* `PATCH api/notes/:id` - updates existing note for logged in user
* `DELETE api/notes/:id` - deletes existing note for logged in user