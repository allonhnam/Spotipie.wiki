# PostgresSQL Database Schema

### `users`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `user_id`         | bigint    | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |

### `tracks`
| column name   | data type | details                   |
|---------------|-----------|---------------------------|
| `track_id`    | integer   | not null, primary key     |
| `album_id`    | integer   | not null, indexed, unique |
| `name`        | string    | not null, indexed, unique |
| `duration`    | string    | not null                  |

### 'artists`
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `artist_id `  | integer   | not null, primary key |
| `name`        | string    | not null, indexed     |
| `genre`       | string    | not null              |

### `albums`
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| `album_id `    | integer   | not null, primary key |
| `artist_id`    | integer   | not null, indexed     |
| `name`         | string    | not null              |
| `release_date` | date      | not null              |

### `playlists`
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `playlist_id` | integer   | not null, primary key |
| `user_id `    | integer   | not null, indexed     |
| `name`        | string    | not null              |


