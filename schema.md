Welcome to Oughtify's database schema page

##  `users`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | primary key               |
| email           | string    | not null, unique, indexed |
| name            | string    | not null (?)              |
| password_digest | string    | not null                  |
| session_token   | string    | not null, unique, indexed |
| birth_date      | date      | not null                  |

- `has_many playlists`
- `has_many likes`
- `has_many follows`


### bonuses

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| username        | string    | not null, unique, indexed |
| country         | string    | not null                  |
| plan_type       | string    | not null                  |
| image_url       | string    |                           |

## `artists`

| column name       | data type | details                  |
|-------------------|-----------|--------------------------|
| id                | integer   | primary key              |
| name              | string    | not null, indexed        |
| bio               | text      |                          |

- `has_many albums`
- `has_many songs through albums`
- index on `name`

### bonuses

| column name       | data type | details                  |
|-------------------|-----------|--------------------------|
| image_url         | string    |                          |
| verified          | boolean   | not null, default: false |
| monthly_listeners | integer   | not null                 |
| on_tour           | boolean   | not null, default: false |
| banner_image_url  | string    |                          |



## `albums`

| column name   | data type | details                             |
|---------------|-----------|-------------------------------------|
| id            | integer   | primary key                         |
| title         | string    | not null                            |
| artist_id     | string    | foreign key, not null               |
| year          | integer   | not null                            |
| date          | date      | not null, default Jan 1, #year      |

- `belongs_to artist`
- `has_many songs`
- unique index on `artist_id`

### bonuses

| column name   | data type | details                             |
|---------------|-----------|-------------------------------------|
| extra_artists | array     | not null, default []                |
| image_url     | boolean   | not null, default empty CD img url  |
| color         | string    | not null, default Spotify dark gray |
| is_lp         | boolean   | not null, default true              |
| is_compilation| boolean   | not null, default false             |

## `songs`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | primary key           |
| title         | string    | not null              |
| length        | string    | not null              |
| album_id      | integer   | foreign key, not null |
| plays         | integer   | not null              |
| number        | integer   | not null              |

- `belongs_to album`
- unique index on `album_id`

### bonus

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| extra_artists | array     | not null, default []  |

## `playlists`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | primary key           |
| title         | string    | not null              |
| user_id       | integer   | foreign key, not null |
| length        | integer   | not null              |
| public        | boolean   | not null, default true|

- `belongs_to user`
- `has_many songs through playlist_songs`
- unique index on `user_id`

### bonuses

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| likes         | integer   | not null              |
| songs         | integer   | not null              |
| image_url     | string    | not null              |
| color         | string    | not null              |

## `playlist_songs`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | primary key           |
| playlist_id   | integer   | foreign key           |
| song_id       | integer   | foreign key           |


- unique index on `[playlist_id,song_id]`


## `likes`

| column name   | data type | details                |
|---------------|-----------|------------------------|
| id            | integer   | primary key            |
| liker_id      | integer   | foreign key, not null  |
| likeable_id   | integer   | polymorphic foreign key|
| likeable_type | string    | polymorphic descriptor |

- `belongs_to liker` (`user`)

## `follows`

| column name       | data type | details                |
|-------------------|-----------|------------------------|
| id                | integer   | primary key            |
| follower_id       | integer   | foreign key, not null  |
| followable_id     | integer   | polymorphic foreign key|
| followable_type   | string    | polymorphic descriptor |

- `belongs_to follower` (`user`)

