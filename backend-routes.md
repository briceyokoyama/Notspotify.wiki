# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `artists`
+ `GET /api/artists/:artistId` - retrieve artist information by artistId

### `albums`
+ `GET /api/albums/:albumId` - retrieve album information by albumId

### `songs`
+ `GET /api/songs/:songId` - retrieve song information by songId

### `playlists`
+ `GET /api/playlists/:playlistId` - retrieve playlist information by playlistId
+ `POST /api/playlists/` - create a new playlist
