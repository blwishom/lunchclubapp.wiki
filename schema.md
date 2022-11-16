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

## has many:
* deals
* lunches


# Lunch

| Column Name     | Data Type | Details          |
|-----------------|-----------|------------------|
| id              | bigint    | primary key      |
| club_id         | bigint    | foreign key      |
| user_id         | bigint    | foreign key      |
| poll_id         | bigint    | foreign key      |
| deal_id         | bigint    | foreign key      |
| name?????       | string    | not null, index  |
| date            | datetime  | not null         |

## belongs to:
* club
* lunch poll

## has many:
* votes
* users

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

# Lunch Poll

| Column Name     | Data Type | Details          |
|-----------------|-----------|------------------|
| id              | bigint    | primary key      |
| deal_options    | string    | not null, unique |
| club_id         | bigint    | foreign key      |
| opening_date    | datetime  | not null         |
| closing_date    | datetime  | not null         |
| created_at      | datetime  | not null         |
| updated_at      | datetime  | not null         |

## belongs to:
* club

## has many:
* votes
* lunches (

# Club
| Column Name     | Data Type | Details          |
|-----------------|-----------|------------------|
| id              | bigint    | primary key      |
| name            | string    | not null, unique |
| location        | string    | not null         |
| admin_id        | bigint    | foreign key      |

## indexes:
* admin_id (__users__)
* name

## belongs to:
* admin_id (__users__)

## has many:
* users
* lunches
* orders

# Votes

| Column Name     | Data Type | Details          |
|-----------------|-----------|------------------|
| id              | bigint    | primary key      |
| user_id         | bigint    | foreign key      |
| lunch_poll_id   | bigint    | foreign key      |
| deal_id         | bigint    | foreign key      |

# indexes:
* user_id
* lunch_poll_id
* deal_id

Three-way uniqueness constraint on (user_id, lunch_poll_id, deal_id)

# belongs to:
* user
* lunch poll
* deal

# Order

| Column Name     | Data Type | Details          |
|-----------------|-----------|------------------|
| id              | bigint    | primary key      |
| lunch_id        | bigint    | foreign key      |
| confirmed       | boolean   | not null         |
| notes           | string    |                  |

# indexes
* lunch_id

# belongs_to:
* lunch

# has many