### users
***
| column | data type | restrictions |
|--------|-----------|--------------|
| id | integer | not null, primary key |
| email | string | restrictions |
| username | string | restrictions |
| password_digest | string | restrictions |
| session_token | string | restrictions |
| created_at | date | restrictions |
| updated_at | date | restrictions |

### notes
***
| column | data type | restrictions |
|--------|-----------|--------------|
| id | integer | not null, primary key |
| text | string | restrictions |
| author_id | integer | foreign key |
| created_at | date | restrictions |
| updated_at | date | restrictions |