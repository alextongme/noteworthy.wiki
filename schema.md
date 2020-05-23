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
| created_at | date | not null |
| updated_at | date | not null |

### `notes`
***
| `column` | `data type` | `restrictions` |
|--------|-----------|--------------|
| id | integer | not null, primary key |
| title | string | not null, unique |
| text | string |  |
| notebook_id | integer | foreign key |
| created_at | date | not null |
| updated_at | date | not null |

### `tags`
***
| `column` | `data type` | `restrictions` |
|--------|-----------|--------------|
| id | integer | not null, primary key |
| tag_name | string |  |
| notebook_id | integer | foreign_key |
| note_id | integer | foreign key |
| created_at | date | not null |
| updated_at | date | not null |

### `shortcuts`
***
| `column` | `data type` | `restrictions` |
|--------|-----------|--------------|
| id | integer | not null, primary key |
| notebook_id | integer | foreign_key |
| note_id | integer | foreign key |
| created_at | date | not null |
| updated_at | date | not null |