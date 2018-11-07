## USERS
-----------------------------------------------------------
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed         |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
-----------------------------------------------------------


## Spots

-----------------------------------------------------------
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| author id       | integer   | not null, indexed         |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
-----------------------------------------------------------

## Reviews

-----------------------------------------------------------
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| author id       | integer   | not null, indexed         |
| title           | string    | not null, indexed         |
| body            | string    | not null                  |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
-----------------------------------------------------------