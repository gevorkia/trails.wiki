Postgres Database Schema

## `users`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| first_name      | string    | not null                  |
| last_name       | string    | not null                  |
| email           | string    | not null, indexed, unique |
| about_me        | text      |                           |
| location        | string    |                           |
| privacy         | boolean   | not null, default false   |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* index on `email, unique: true'
* index on `session_token, unique: true'
* boolean for 'privacy, default: false' 
* optional profile photo (AWS)

* a `user` will have a `has_many` association with `reviews`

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
| trail_id    | integer   | not null, indexed, unique |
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
| description    | integer   | not null                               |
| length         | float     | not null                               |
| difficulty     | string    | not null                               |
| elevation_gain | integer   | not null                               |
| route_type     | string    | not null                               |
| usage          | string    |                                        |
| park_id        | integer   | not null, indexed, foreign key         |
| lat            | float     | not null                               |
| lng            | float     | not null                               |
| created_at     | datetime  | not null                               |
| updated_at     | datetime  | not null                               |

* index on `name, unique: true`
* index on `park_id`
* `park_id` references `parks` table

* a `trail` will have a `has_many` association with `reviews`
* a `trail` will have a `has_many` association with `photos`

## `parks`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, indexed, primary key |
| name        | string    | not null                       |
| description | text      | not null                       |
| state       | string    | not null                       |
| country     | string    | not null                       |
| lat         | float     | not null                       |
| lng         | float     | not null                       |
| trail_id    | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* index on `trail_id`
* `trail_id` references `trails` table

* a `park` will have an association with many `trails`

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