## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users/:id` - returns a user
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `tracks`
* `GET /api/tracks` - returns all tracks
* `GET /api/tracks/:id` - returns a track
* `POST /api/tracks` - creates a track
* `PATCH /api/tracks/:id` - edits a track
* `DELETE /api/tracks/:id` - removes a track

### `playlists`
* `GET /api/playlists` - returns all playlists
* `GET /api/playlists/:user_id` - returns playlists created by a user (member route)
* `GET /api/playlists/:id` - returns a playlist
* `POST /api/playlists` - creates a playlist
* `PATCH /api/playlists/:id` - edits a playlist
* `DELETE /api/playlists/:id` - removes a playlist

### `playlist_tracks`
* `POST /api/playlist_tracks` - adds a track to a playlist
* `DELETE /api/playlist_tracks/:id` - removes a track from a playlist

### `likes`
* `POST /api/likes` - likes a track
* `DELETE /api/likes/:id` - unlikes a track

### `comments`
* `POST /api/comments` - creates a comment
* `DELETE /api/comments/:id` - removes a comment

### `reposts`
* `POST /api/reposts` - reposts a track
* `DELETE /api/reposts/:id` - removes a repost

### `follows`
* `POST /api/follows` - follows a user
* `DELETE /api/follows/:id` - unfollows a user