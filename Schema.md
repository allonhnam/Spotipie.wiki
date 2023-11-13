# PostgresSQL Database Schema

### `users`
| column name       | data type | details               |
|-------------------|-----------|-----------------------|
| `id`              | bigint    | not null, primary key |
| `username`        | string    | not null              |
| `email`           | string    | not null              |
| `password_digest` | string    | not null              |
| `session_token`   | string    | not null              |

* index on `user_id, unique: true`
* index on `email, unique: true`
* index on `username, unique: true`
* index on `session_token, unique: true`
* `has_many :playlists`
* `has_many :tracks`

### `tracks`
| column name   | data type | details                |
|---------------|-----------|------------------------|
| `id`          | integer   | not null, primary key  |
| `album_id`    | integer   | not null, foreign key  |
| `playlist_id` | integer   | not null, foreign key  |
| `title`       | string    | not null               |
| `duration`    | string    | not null               |
| `genre`       | string    | not null               |
* index on `album_id, unique: true`
* index on `id, unique: true`
* index on `playlist_id, unique: true`
* index on `title`
* `playlist_id` references `playlists`
* `album_id` references `albums`
* `belongs_to :playlists`
* `belongs_to :artist`
* `belongs_to :album`

### `artists`
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id `         | integer   | not null, primary key |
| `name`        | string    | not null.             |

* index on `id, unique: true`
* index on `name`
* `has_many :albums`
* `has_many :tracks`

### `albums`
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| `album_id `    | integer   | not null, primary key |
| `artist_id`    | integer   | not null, foreign key |
| `title`        | string    | not null              |
| `year`         | integer   | not null              |
| `img_url`      | integer   | not null              |
* index on `album_id, unique: true`
* has_many `:tracks`

### `playlists`
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `user_id `    | integer   | not null, foreign key |
| `name`        | string    | not null              |
| `description` | text      |                       |
* index on `id, unique: true`
* index on `user_id`
* `user_id` references `users`
* `has_many tracks`


