### `users`
***
| `column` | `data type` | `restrictions` |
|--------|-----------|--------------|
| id | integer | not null, primary key |
| email | string | not null, unique |
| username | string | not null, unique |
| password_digest | string | not null |
| session_token | string | not null, unique |
| created_at | date | not null |
| updated_at | date | not null |

### `notebooks`
***
| `column` | `data type` | `restrictions` |
|--------|-----------|--------------|
| id | integer | not null, primary key |
| name | string | not null |
| author_id | integer | not null, foreign key |
| shortcut | boolean | not null, false default |
| created_at | date | not null |
| updated_at | date | not null |

### `notes`
***
| `column` | `data type` | `restrictions` |
|--------|-----------|--------------|
| id | integer | not null, primary key |
| title | string | not null, unique |
| body | string |  |
| notebook_id | integer | foreign key |
| shortcut | boolean | not null, false default |
| created_at | date | not null |
| updated_at | date | not null |

### `users_tags`
***
| `column` | `data type` | `restrictions` |
|--------|-----------|--------------|
| id | integer | not null, primary key |
| user_id | integer | not null, foreign key |
| tag_id | integer |  |
| created_at | date | not null |
| updated_at | date | not null |

### `tags`
***
| `column` | `data type` | `restrictions` |
|--------|-----------|--------------|
| id | integer | not null, primary key |
| tag_name | string | not null, unique |
| created_at | date | not null |
| updated_at | date | not null |

### `tagged_notes`
***
| `column` | `data type` | `restrictions` |
|--------|-----------|--------------|
| id | integer | not null, primary key |
| tag_id | integer | not null, foreign key |
| note_id | integer | not null, foreign key |
| created_at | date | not null |
| updated_at | date | not null |

### `tagged_notebooks`
***
| `column` | `data type` | `restrictions` |
|--------|-----------|--------------|
| id | integer | not null, primary key |
| tag_id | integer | not null, foreign key |
| notebook_id | integer | not null, foreign key |
| created_at | date | not null |
| updated_at | date | not null |