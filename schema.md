Database Models note: A __user__ superclass can be created with the following:
| Column Name     | Data Type | Details          |
|-----------------|-----------|------------------|
| id              | bigint    | primary key      |
| name            | string    | not null, index  |
| username        | string    | not null, unique |
| email           | string    | not null, unique |
| password_digest | string    | not null         |
| created_at      | datetime  | not null         |
| updated_at      | datetime  | not null         |

From which __member__, __restaurant, and __club__ inherit

# Members table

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
| name            | string    | not null, index  |
| address         | string    | not null, unique |
| email           | string    | not null, unique |
| phone           | bigint    | foreign key      |
| password_digest | string    | not null         |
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
| deal_id         | bigint    | foreign key, null |
| name            | string    | not null, index   |
| lunch_date      | datetime  | not null          |
| poll_open_date  | datetime  | not null          |
| poll_close_date | datetime  | not null          |

## belongs to:
* club
* deal (this can be optional, until poll closes)

## has many:
* poll options
* members

## has many through:
* deal choices (__deals__ through __poll_options__)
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
| username        | string    | not null, unique |
| email           | string    | not null, unique |
| password_digest | string    | not null         |
| created_at      | datetime  | not null         |
| updated_at      | datetime  | not null         |

## indexes:
* name
* username
* email

## belongs to:

## has many:
* members
* lunches
* orders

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

# Order

| Column Name     | Data Type | Details          |
|-----------------|-----------|------------------|
| id              | bigint    | primary key      |
| lunch_id        | bigint    | foreign key      |
| confirmed       | boolean   | not null         |
| notes           | string    |                  |

# indexes
* lunch_id

Can have lunch_id be unique to prevent app from sending duplicate orders due to server errors or on restaurant side

# belongs_to:
* lunch

# has many