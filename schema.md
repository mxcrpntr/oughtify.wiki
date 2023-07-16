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
| image_url       | string    |                           |

## Artists Table

| column name       | data type | details                  |
|-------------------|-----------|--------------------------|
| id                | integer   | primary key              |
| name              | string    | not null, indexed        |
| image_url         | string    |                          |
| verified          | boolean   | not null, default: false |
| monthly_listeners | integer   | not null                 |
| on_tour           | boolean   | not null, default: false |
| banner_image_url  | string    |                          |
| bio               | text      |                          |



## Albums Table

| column name   | data type | details                             |
|---------------|-----------|-------------------------------------|
| id            | integer   | primary key                         |
| title         | string    | not null                            |
| artist_id     | string    | foreign key, not null               |
| year          | integer   | not null                            |
| date          | date      | not null, default Jan 1, #year      |
| extra_artists | array     | not null, default []                |
| image_url     | boolean   | not null, default empty CD img url  |
| color         | string    | not null, default Spotify dark gray |
| is_lp         | boolean   | not null, default true              |
| is_compilation| boolean   | not null, default false             |

## Songs Table

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | primary key           |
| title         | string    | not null              |
| length        | string    | not null              |
| artist_id     | integer   | foreign key, not null |
| album_id      | integer   | foreign key, not null |
| extra_artists | array     | not null, default []  |
| plays         | integer   | not null              |
| number        | integer   | not null              |

## Playlists Table

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | primary key           |
| title         | string    | not null              |
| user_id       | integer   | foreign key, not null |
| likes         | integer   | not null              |
| songs         | integer   | not null              |
| length        | integer   | not null              |
| public        | boolean   | not null, default true|
| image_url     | string    | not null              |
| color         | string    | not null              |


## Likes Table

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | primary key           |
| liker_id      | integer   | foreign key, not null |
| album_id      | integer   | foreign key           |
| playlist_id   | integer   | foreign key           |
| song_id       | integer   | foreign key           |

## Follows Table

| column name       | data type | details               |
|---------------    |-----------|-----------------------|
| id                | integer   | primary key           |
| follower_id       | integer   | foreign key, not null |
| artist_id         | integer   | foreign key           |
| user_id           | integer   | foreign key           |

## Libraries Table

| column name   | data type | details                       |
|---------------|-----------|-------------------------------|
| id            | integer   | primary key                   |
| user_id       | integer   | foreign key, not null, unique |
