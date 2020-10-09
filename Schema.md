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

* index on `email, unique: true`
* index on `session_token, unique: true`
* boolean for 'privacy, default: false`
* optional profile photo (AWS)

* a `user` will have a `has_many` association with `reviews`

## `trails`

| column name    | data type | details                                |
|----------------|-----------|----------------------------------------|
| id             | integer   | not null, indexed primary key          |
| name           | string    | not null, indexed, unique              |
| difficulty     | string    | not null                               |
| summary        | text      | not null                               |
| description    | text      | not null                               |
| length         | float     | not null                               |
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
| type        | string    | not null                       |
| summary     | text      | not null                       |
| description | text      | not null                       |
| location    | string    | not null                       |
| acreage     | integer   | not null                       |
| contact     | string    | not null                       |
| website     | string    | not null                       |
| lat         | float     | not null                       |
| lng         | float     | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |


* a `park` will have an association with many `trails`

## `reviews`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| date          | date      | not null                       |
| rating        | integer   | not null                       |
| review        | text      | not null                       |
| activity      | text      | not null                       |
| date          | text      | not null                       |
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

## `tags`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |
| tag_type    | string    | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

## `taggable`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| tag_id        | integer   | not null, indexed, foreign key |
| taggable_id   | integer   | not null, indexed, foreign key |
| taggable_type | string    | not null                       |
| created_at    | datetime  | not null                       |
| updated_at    | datetime  | not null                       |

* index on `tag_id`
* `tag_id` references `tags` table
* index on `taggable_id`
* polymorphic assication with `hikes`, `reviews`, and `parks` tables. `taggable_id` and `taggable_type` reference these three tables.
* `[tag_id, taggable_id, taggable_type], unique: true`