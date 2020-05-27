### `users`
***
| `column` | `data type` | `restrictions` |
|--------|-----------|--------------|
| id | integer | not null, primary key |
| email | string | not null, unique |
| username | string | not null, unique |
| password_digest | string | not null |
| session_token | string | not null, unique |
| first_name | string | not null |
| last_name | string | not null |
| created_at | date | not null |
| updated_at | date | not null |
* index on username, unique
* index on email, unique
* index on session_token, unique

### `user_notebooks`
***
| `column` | `data type` | `restrictions` |
|--------|-----------|--------------|
| id | integer | not null, primary key |
| user_id | integer | not null, foreign key |
| notebook_id | integer | not null, foreign key |
| created_at | date | not null |
| updated_at | date | not null |
* index on [user_id, notebook_id], unique

### `notebooks`
***
| `column` | `data type` | `restrictions` |
|--------|-----------|--------------|
| id | integer | not null, primary key |
| name | string | not null |
| created_at | date | not null |
| updated_at | date | not null |

### `notebook_notes`
***
| `column` | `data type` | `restrictions` |
|--------|-----------|--------------|
| id | integer | not null, primary key |
| notebook_id | integer | not null, foreign key |
| note_id | integer | not null, foreign key |
| created_at | date | not null |
| updated_at | date | not null |
* index on [note_id, notebook_id], unique

### `user_notes`
***
| `column` | `data type` | `restrictions` |
|--------|-----------|--------------|
| id | integer | not null, primary key |
| user_id | integer | not null, foreign key |
| note_id | integer | not null, foreign key |
| created_at | date | not null |
| updated_at | date | not null |
* index on [user_id, note_id], unique

### `notes`
***
| `column` | `data type` | `restrictions` |
|--------|-----------|--------------|
| id | integer | not null, primary key |
| title | string | |
| body | string |  |
| created_at | date | not null |
| updated_at | date | not null |

### `user_tags`
***
| `column` | `data type` | `restrictions` |
|--------|-----------|--------------|
| id | integer | not null, primary key |
| user_id | integer | not null, foreign key |
| tag_id | integer |  |
| created_at | date | not null |
| updated_at | date | not null |
* index on [user_id, tag_id], unique

### `tags`
***
| `column` | `data type` | `restrictions` |
|--------|-----------|--------------|
| id | integer | not null, primary key |
| name | string | not null |
| created_at | date | not null |
| updated_at | date | not null |
* index on name

### `note_tags`
***
| `column` | `data type` | `restrictions` |
|--------|-----------|--------------|
| id | integer | not null, primary key |
| tag_id | integer | not null, foreign key |
| note_id | integer | not null, foreign key |
| created_at | date | not null |
| updated_at | date | not null |
* index on [note_id, tag_id], unique

### `notebook_tags`
***
| `column` | `data type` | `restrictions` |
|--------|-----------|--------------|
| id | integer | not null, primary key |
| tag_id | integer | not null, foreign key |
| notebook_id | integer | not null, foreign key |
| created_at | date | not null |
| updated_at | date | not null |
* index on [tag_id, notebook_id], unique