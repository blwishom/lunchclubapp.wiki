# users

| Column Name     | Data Type | Details          |
|-----------------|-----------|------------------|
| id              | bigint    | primary key      |
| name            | string    | not null, index  |
| username        | string    | not null, unique |
| email           | string    | not null, unique |
| club_id         | bigint    | foreign key      |
| password_digest | string    | not null         |
| created_at      | datetime  | not null         |
| updated_at      | datetime  | not null         |

## indexes
* index on __name__
* index on __username__, unique: __true__
* index on __email__, unique: __true__

## belongs to:
* club (__club_id__)


## has many:
* votes
* lunches
## has many through:
* lunch polls through __votes__
* orders through __lunches__

# Restaurant

| Column Name     | Data Type | Details          |
|-----------------|-----------|------------------|
| id              | bigint    | primary key      |
| admin_id        | bigint    | foreign key      |
| name            | string    | not null, index  |
| address         | string    | not null, unique |
| email           | string    | not null, unique |
| phone           | bigint    | foreign key      |
| password_digest | string    | not null         |
| created_at      | datetime  | not null         |
| updated_at      | datetime  | not null         |