# Members table

| Column Name     | Data Type | Details          |
|-----------------|-----------|------------------|
| id              | bigint    | primary key      |
| name            | string    | not null, index  |
| username        | string    | not null, unique |
| email           | string    | not null         |
| club_id         | bigint    | foreign key      |
| password_digest | string    | not null         |
| member_type     | enum      | not null         |
| last_login      | datetime  | not null         |
| created_at      | datetime  | not null         |
| updated_at      | datetime  | not null         |

`member_type` enum can be "regular", "admin", "banned", or "restaurant"

## indexes
* index on __name__
* index on __username__, unique: __true__

Email need not be unique so that user can create another account to join another club.

## belongs to:
* club (__club_id__)

## has many:
* votes
* lunches
## has many through:
* poll_options through __votes__

# Restaurant

| Column Name     | Data Type | Details          |
|-----------------|-----------|------------------|
| id              | bigint    | primary key      |
| name            | string    | not null, index  |
| address         | string    | not null, unique |
| owner_id        | bigint    | foreign key      |
| phone           | bigint    | not null         |
| created_at      | datetime  | not null         |
| updated_at      | datetime  | not null         |

## has many:
* deals
* lunches

# Lunch

| Column Name     | Data Type | Details           |
|-----------------|-----------|-------------------|
| id              | bigint    | primary key       |
| club_id         | bigint    | foreign key       |
| deal_id         | bigint    | foreign key       |
| name            | string    | not null, index   |
| lunch_date      | datetime  | not null          |
| poll_open_date  | datetime  | not null          |
| poll_close_date | datetime  | not null          |
| confirmed       | boolean   | default: false    |
| notes           | string    | default: ""       | 

## belongs to:
* club
* deal (this can be optional, until poll closes)

## has many:
* poll_options

## has many through:
* deal_choices (__deals__ through __poll_options__)
* votes (__votes__ through __poll_options__)
* voters (__members__ through __votes__ through __poll_options__)

Notes: Open date can default to time poll was created.
Poll close date can default to 24 hours before lunch date.
Both of these can be set on the frontend
deal_id can be optional, until poll closes

# Deal

| Column Name     | Data Type | Details          |
|-----------------|-----------|------------------|
| id              | bigint    | primary key      |
| items           | string    | not null, unique |
| price           | float     | not null         |
| restaurant_id   | bigint    | foreign key      |
| created_at      | datetime  | not null         |
| updated_at      | datetime  | not null         |

## belongs to:
* restaurant

## has many:
* lunches (restaurant cares how popular a deal is, and their capacity to make lunches)

# Poll Options Table

| Column Name     | Data Type | Details          |
|-----------------|-----------|------------------|
| id              | bigint    | primary key      |
| lunch_id        | bigint    | foreign key      |
| deal_id         | bigint    | foreign key      |

## belongs to:
* lunch
* deal

## has many:
* votes

# Club
| Column Name     | Data Type | Details          |
|-----------------|-----------|------------------|
| id              | bigint    | primary key      |
| name            | string    | not null, unique |
| location        | string    | not null         |
| owner_id        | bigint    | foreign key      |
| join_code       | varchar(6)| not null         |
| created_at      | datetime  | not null         |
| updated_at      | datetime  | not null         |

To create a member and join a club, you must enter the current join code, which owner can periodically change for security reasons.

## indexes:
* name


## belongs to:

## has many:
* members
* lunches

# Votes

| Column Name     | Data Type | Details          |
|-----------------|-----------|------------------|
| id              | bigint    | primary key      |
| member_id       | bigint    | foreign key      |
| poll_option_id  | bigint    | foreign key      |

# indexes:
* member_id
* poll_option_id

Uniqueness constraint on (member_id, poll_option_id)

# belongs to:
* member
* poll option
