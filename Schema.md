Postgres Database Schema

## `users`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| name            | string    | not null, indexed, unique |
| location        | string    |                           |
| about me        | text      |                           |
| privacy         | boolean   | not null                  |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* index on `name`, unique: true
* index on `email`, unique: true
* index on `session_token`, unique: true

## `reviews`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null                  |
| date        | date      | not null                  |
| rating      | integer   | not null                  |
| review      | text      | not null                  |
| hike_id     | integer   | not null, indexed, unique |
| user_id     | integer   | not null, indexed, unique |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |

* index on `hike_id`, unique: true
* index on `user_id`, unique: true
* (additional db constraint possible for review on date of hike per user)

## `photos`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null                  |
| caption     | string    |                           |
| hike_id     | integer   | not null, indexed, unique |
| user_id     | integer   | not null, indexed, unique |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |

* index on hike_id, unique: true
* index on user_id, unique: true

## `hikes`

| column name    | data type | details  |
|----------------|-----------|----------|
| id             | integer   | not null |
| name           | string    | not null |
| description    | integer   | not null |
| length         | float     | not null |
| difficulty     | string    | not null |
| elevation_gain | integer   | not null |
| route_type     | string    | not null |
| usage          | string    |          |
| latitude       | float     | not null |
| longitude      | float     | not null |
| created_at     | datetime  | not null |
| updated_at     | datetime  | not null |

(may need additional tables. such as hike tags like those visible below the length on this link: https://www.alltrails.com/trail/us/california/beaudry-loop)