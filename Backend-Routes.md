# Backend Routes

## HTML
- `GET /` - `StaticPagesController#FrontendIndex`

## API Endpoints
### Users
- `POST /api/users` — Create a new user.
- `GET /api/users/:user_id` — Get a user by user_id.
- `PATCH /api/users/:user_id` — Update user details by user_id.
- `DELETE /api/users/:user_id` — Delete a user by user_id.


### Sessions
- `GET /api/session` - restore session
- `POST /api/session` - log in
- `DELETE /api/session` - log out


### Tracks
- `POST /api/tracks` — Create a new track.
- `GET /api/tracks/:track_id` — Get a track by track_id.
- `PATCH /api/tracks/:track_id` — Update track details by track_id.
- `DELETE /api/tracks/:track_id` — Delete a track by track_id.
- `GET /api/tracks` — Get a list of all tracks

### Artists
- `POST /api/artists` — Create a new artist.
- `GET /api/artists/:artist_id` — Get a specific artist by artist_id.
- `PATCH /api/artists/:artist_id` — Update artist details by artist_id.
- `DELETE /api/artists/:artist_id` — Delete an artist by artist_id.
- `GET /api/artists` — Get a list of all artists

### Albums
- `POST /api/albums` — Create a new album.
- `GET /api/albums/:album_id` — Get a specific album by album_id.
- `PATCH /api/albums/:album_id` — Update album details by album_id.
- `DELETE /api/albums/:album_id` — Delete an album by album_id.
- `GET /api/albums` — Get a list of all albums

### Playlists
- `POST /api/playlists` — Create a new playlist.
- `GET /api/playlists/:playlist_id` — Get a specific playlist by playlist_id.
- `PATCH /api/playlists/:playlist_id` — Update playlist details by playlist_id.
- `DELETE /api/playlists/:playlist_id` — Delete a playlist by playlist_id.
- `GET /api/playlists` — Get a list of all playlists

### Relationships / Nested Routes
- `GET /api/users/:user_id/playlists` — Get all playlists for a specific user.
- `GET /api/artists/:artist_id/albums` — Get all albums for a specific artist.
- `GET /api/albums/:album_id/tracks` — Get all tracks for a specific album.
- `GET /api/artists/:artist_id/tracks` — Get all tracks for a specific artist.

