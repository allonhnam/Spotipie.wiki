# PostgresSQL Database Schema

### `users`
| column name       | data type | details               |
|-------------------|-----------|-----------------------|
| `user_id`         | bigint    | not null, primary key |
| `username`        | string    | not null              |
| `email`           | string    | not null              |
| `password_digest` | string    | not null              |
| `session_token`   | string    | not null              |

* index on `user_id, unique: true`
* index on `email, unique: true`
* index on `username, indexed, unique: true`
* index on `session_token, unique: true`
* `has_many :playlists`

### `tracks`
| column name   | data type | details                |
|---------------|-----------|------------------------|
| `track_id`    | integer   | not null, primary key  |
| `album_id`    | integer   | not null, foreign key  |
| `name`        | string    | not null               |
| `duration`    | string    | not null               |
* index on `album_id, unique: true`
* index on `track_id, unique: true`
* index on `name`
* `has_many :playlists`
* `has_one :artist`

### `artists`
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `artist_id `  | integer   | not null, primary key |
| `name`        | string    | not null.             |
| `genre`       | string    | not null              |
* index on `artist_id, unique: true`
* index on `name`
* `has_many :albums`
* `has_many :tracks`

### `albums`
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| `album_id `    | integer   | not null, primary key |
| `artist_id`    | integer   | not null, foreign key |
| `name`         | string    | not null              |
| `release_date` | date      | not null              |
* index on `album_id, unique: true`
* has_many `:tracks`

### `playlists`
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `playlist_id` | integer   | not null, primary key |
| `user_id `    | integer   | not null, foreign key |
| `name`        | string    | not null              |
* index on` playlist_id, unique: true`

