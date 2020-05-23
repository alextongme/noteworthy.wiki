### users
***
| column | data type | restrictions |
|--------|-----------|--------------|
| id | integer | not null, primary key |
| email | string | restrictions |
| username | string | restrictions |
| password_digest | string | restrictions |
| session_token | string | restrictions |
| created_at | date | not null |
| updated_at | date | not null |

### notebooks
***
| column | data type | restrictions |
|--------|-----------|--------------|
| id | integer | not null, primary key |
| name | string | restrictions |
| author_id | integer | foreign key |
| created_at | date | not null |
| updated_at | date | not null |

### notes
***
| column | data type | restrictions |
|--------|-----------|--------------|
| id | integer | not null, primary key |
| text | string | restrictions |
| notebook_id | integer | foreign key |
| created_at | date | not null |
| updated_at | date | not null |

### tags
***
| column | data type | restrictions |
|--------|-----------|--------------|
| id | integer | not null, primary key |
| tag_name | string | restrictions |
| notebook_id | integer | foreign_key |
| note_id | integer | foreign key |
| created_at | date | not null |
| updated_at | date | not null |

### shortcuts
***
| column | data type | restrictions |
|--------|-----------|--------------|
| id | integer | not null, primary key |
| notebook_id | integer | foreign_key |
| note_id | integer | foreign key |
| created_at | date | not null |
| updated_at | date | not null |