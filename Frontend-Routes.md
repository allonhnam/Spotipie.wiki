* `/`
+ `Splash`

`/login`
`SessionForm (POST /api/session)`

`/signup`
`SessionForm (POST /api/users)`

`/users`
`UserIndex (GET /api/users)`

`/users/:userId`
`ProfileComponent (GET /api/users/:user_id)`

`/users/:userId/edit`
`UserForm (PATCH /api/users/:user_id)`

`/users/:userId/playlists`
`PlaylistIndex (GET /api/users/:user_id/playlists)`

`/tracks/new`
`TrackForm (POST /api/tracks)`

`/tracks/:trackId`
`TrackShow (GET /api/tracks/:track_id)`

`/tracks/:trackId/edit`
`TrackForm (PATCH /api/tracks/:track_id)`

`/artists/new`
`ArtistForm (POST /api/artists)`

`/artists/:artistId`
`ArtistShow (GET /api/artists/:artist_id)`

`/artists/:artistId/edit`
`ArtistForm (PATCH /api/artists/:artist_id)`

`/artists/:artistId/albums`
`AlbumIndex (GET /api/artists/:artist_id/albums)`

`/artists/:artistId/tracks`
`TrackIndex (GET /api/artists/:artist_id/tracks)`

`/albums/new`
`AlbumForm (POST /api/albums)`

`/albums/:albumId`
`AlbumShow (GET /api/albums/:album_id)`

`/albums/:albumId/edit`
`AlbumForm (PATCH /api/albums/:album_id)`

`/albums/:albumId/tracks`
`TrackIndex (GET /api/albums/:album_id/tracks)`

`/playlists/new`
`PlaylistForm (POST /api/playlists)`

`/playlists/:playlistId`
`PlaylistShow (GET /api/playlists/:playlist_id)`

`/playlists/:playlistId/edit`
`PlaylistForm (PATCH /api/playlists/:playlist_id)`

