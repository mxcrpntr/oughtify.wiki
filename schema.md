Welcome to Oughtify's database schema page

## Users Table

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | primary key               |
| username        | string    | not null, unique, indexed |
| email           | string    | not null, unique, indexed |
| name            | string    | not null (?)              |
| password_digest | string    | not null                  |
| session_token   | string    | not null, unique, indexed |
| birth_date      | date      | not null                  |
| country         | string    | not null                  |
| plan_type       | string    | not null                  |

## Artists Table

| column name       | data type | details                  |
|-------------------|-----------|--------------------------|
| id                | integer   | primary key              |
| name              | string    | not null, indexed        |
| image_url         | string    |                          |
| verified          | boolean   | not null, default: false |
| monthly_listeners | integer   | not null                 |

## Albums Table

| column name | data type | details |
|-------------|-----------|---------|
| id          | integer   |         |
| title       | string    |         |
| artist_id   | string    |         |
| image_url   | boolean   |         |

## Songs Table

| column name | data type | details |
|-------------|-----------|---------|
| id          | integer   |         |
| title       | string    |         |
| length      | string    |         |
| artist_id   | boolean   |         |
| album_id    | integer   |         |
| plays       | integer   |         |
| number      | integer   |         |