Postgres Database Schema

## `users`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| first_name      | string    | not null                  |
| last_name       | string    | not null                  |
| email           | string    | not null, indexed, unique |
| about_me        | text      |                           |
| city            | string    |                           |
| state           | string    |                           |
| country         | string    |                           |
| privacy         | boolean   | not null, default false   |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* index on `email, unique: true'
* index on `session_token, unique: true'
* boolean for 'privacy, default: false' 
* optional profile photo 

## `reviews`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| date          | date      | not null                       |
| rating        | integer   | not null                       |
| review        | text      | not null                       |
| activity      | text      | not null                       |
| activity_date | text      | not null                       |
| trail_id      | integer   | not null, indexed, foreign key |
| user_id       | integer   | not null, indexed, foreign key |
| created_at    | datetime  | not null                       |
| updated_at    | datetime  | not null                       |

* index on `trail_id`
* `trail_id` references `trails` table
* index on `user_id`
* `user_id` references `users` table
* `[trail_id, user_id], unique: true`

## `photos`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| caption     | string    |                           |
| trail_id     | integer   | not null, indexed, unique |
| user_id     | integer   | not null, indexed, unique |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |

* index on `trail_id`
* `trail_id` references `trails` table
* index on `user_id`
* `user_id` references `users` table

## `trails`

| column name    | data type | details                                |
|----------------|-----------|----------------------------------------|
| id             | integer   | not null, indexed primary key          |
| name           | string    | not null, indexed, unique              |
| location       | string    | not null                               |
| description    | integer   | not null                               |
| length         | float     | not null                               |
| difficulty     | string    | not null                               |
| elevation_gain | integer   | not null                               |
| route_type     | string    | not null                               |
| usage          | string    |                                        |
| park_id        | integer   | not null, indexed, foreign key.        |
| latitude       | float     | not null                               |
| longitude      | float     | not null                               |
| created_at     | datetime  | not null                               |
| updated_at     | datetime  | not null                               |

* index on `id` (parks and trails are searchable)
* index on `name, unique: true`
* index on `park_id`
* `park_id` references `parks` table
* location will refer to city or region and the state (limited within USA) 

## `labels`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| name        | string    | not null                       |
| trail_id    | integer   | not null, indexed, foreign key |
| review_id   | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* index on `trail_id`
* `trail_id` references `trails` table
* index on `review_id`
* `review_id` references `reviews` table

## `parks`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, indexed, primary key |
| name        | string    | not null                       |
| description | text      | not null                       |
| state       | string    | not null                       |
| country     | string    | not null                       |
| longitude   | float     | not null                       |
| latitude    | float     | not null                       |
| trail_id    | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* index on `id` (parks and trails are searchable)
* index on `trail_id`
* `trail_id` references `trails` table