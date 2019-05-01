# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET/api/users/:userId` - retrieve user info matching userId
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `artists`
+ `GET /api/artists?search=<searchText>` - retrieve artists matching searchText
+ `GET /api/artists/:artistId` - retrieve artist information by artistId

### `albums`
+ `GET /api/albums?search=<searchText>` - retrieve albums matching searchText
+ `GET /api/albums/:albumId` - retrieve album information by albumId

### `songs`
+ `GET /api/songs?search=<searchText>` - retrieve songs matching searchText
+ `GET /api/songs/:songId` - retrieve song information by songId

### `playlists`
+ `GET /api/playlists?search=<searchText>` - retrieve playlists matching searchText
+ `GET /api/playlists/:playlistId` - retrieve playlist information by playlistId
+ `POST /api/playlists/` - create a new playlist
+ `PATCH /api/playlists/:playlistId` - edit a playlist matching playlistId
+ `DELETE /api/playlists/:playlistId` - delete playlist matching playlistId
