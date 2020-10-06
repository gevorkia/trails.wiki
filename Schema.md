Postgres Database Schema

## users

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

* index on name, unique: true
* index on email, unique: true
* index on session_token, unique: true

## reviews

| column name | data type | details  |
|-------------|-----------|----------|
| id          | integer   | not null |
| date        | date      | not null |
| rating      | integer   | not null |
| review      | text      | not null |
| hike_id     | integer   | not null |
| user_id     | integer   | not null |
| created_at  | datetime  | not null |
| updated_at  | datetime  | not null |

* index on hike_id, unique: true
* index on user_id, unique: true
* (additional db constraint possible for review on date of hike per user)

## photos

| column name | data type | details  |
|-------------|-----------|----------|
| id          | integer   | not null |
| caption     | string    |          |
| hike_id     | integer   | not null |
| user_id     | integer   | not null |
| created_at  | datetime  | not null |
| updated_at  | datetime  | not null |

* index on hike_id, unique: true
* index on user_id, unique: true

(hike table to come, location data for mapping?) 