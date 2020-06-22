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
* `GET /api/tracks` - returns relevant tracks (filtered by data/params)
* `GET /api/tracks/:id` - returns a track
* `GET /api/users/:user_id/tracks` - returns tracks created by a user
* `POST /api/tracks` - creates a track
* `PATCH /api/tracks/:id` - edits a track
* `DELETE /api/tracks/:id` - removes a track

### `playlists`
* `GET /api/users/:user_id/playlists/:id` - returns a playlist
* `GET /api/users/:user_id/playlists` - returns playlists created by a user
* `POST /api/playlists` - creates a playlist
* `PATCH /api/playlists/:id` - edits a playlist
* `DELETE /api/playlists/:id` - removes a playlist

### `playlist_tracks`
* `POST /api/playlists/:playlist_id/tracks/:id` - adds a track to a playlist
* `DELETE /api/playlists/:playlist_id/tracks/:id` - removes a track from a playlist

### `likes`
* `POST /api/tracks/:track_id/likes` - likes a track
* `DELETE /api/tracks/:track_id/likes` - unlikes a track

### `comments`
* `POST /api/tracks/:track_id/comments` - creates a comment
* `DELETE /api/tracks/:track_id/comments/:id` - removes a comment

### `reposts`
* `POST /api/tracks/:track_id/reposts` - reposts a track
* `DELETE /api/tracks/:track_id/reposts/:id` - removes a repost

### `follows`
* `POST /api/users/:user_id/follows` - follows a user
* `DELETE /api/users/:user_id/follows/:id` - unfollows a user