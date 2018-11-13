## USERS
--------------------------------------------------------------------
| column name     | data type | details                            |
|-----------------|-----------|------------------------------------|
| id              | integer   | not null, primary key, indexed     |
| username        | string    | not null, indexed                  |
| email           | string    | not null, indexed                  |
| password_digest | string    | not null                           |
| session_token   | string    | not null, indexed                  |
| created_at      | datetime  | not null                           |
| updated_at      | datetime  | not null                           |
--------------------------------------------------------------------


## Listings

------------------------------------------------------------------|
| column name     | data type | details                           |
|-----------------|-----------|-----------------------------------|
| id              | integer   | not null, primary key, indexed    |
| owner_id        | integer   | not null, foreign key, unique     |
| title           | string    | not null                          |
| description     | string    | not null                          |
| address         | string    | not null                          |
| price           | integer   | not null                          |
| latitude        | float     | not null                          |
| longitude       | float     | not null                          |
| created_at      | datetime  | not null                          |
| updated_at      | datetime  | not null                          |
-------------------------------------------------------------------


## Bookings

--------------------------------------------------------------------
| column name     | data type | details                            |
|-----------------|-----------|------------------------------------|
| id              | integer   | not null, primary key, indexed     |
| renter_id       | integer   | not null, foreign key              |
| listing_id      | integer   | not null, foreign key              |
| price           | integer   | not null                           |
| date_start      | datetime  | not null                           |
| date_end        | datetime  | not null                           |
| created_at      | datetime  | not null                           |
| updated_at      | datetime  | not null                           |
--------------------------------------------------------------------

## Reviews

--------------------------------------------------------------------
| column name     | data type | details                            |
|-----------------|-----------|------------------------------------|
| id              | integer   | not null, primary key, indexed     |
| author_id       | integer   | not null, foreign key              |
| listing_id      | integer   | not null, foreign key              |
| body            | string    | not null                           |
| rating          | float     | not null                           |
| created_at      | datetime  | not null                           |
| updated_at      | datetime  | not null                           |
--------------------------------------------------------------------

