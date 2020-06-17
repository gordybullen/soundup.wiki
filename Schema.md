## `users`
| **column name**   | **data type**  | **details**               |
|-------------------|----------------|---------------------------|
| `id`              | integer        | not null, primary key     |
| `username`        | string         | not null, indexed, unique |
| `email`           | string         | not null, indexed, unique |
| `password_digest` | string         | not null                  |
| `session_token`   | string         | not null, indexed, unique |
| `location`        | string         |                           |
| `about`           | text           |                           |
| `created_at`      | datetime       | not null                  |
| `updated_at`      | datetime       | not null                  |
<br />

## `tracks`
| **column name**   | **data type**  | **details**               |
|-------------------|----------------|---------------------------|
| `id`              | integer        | not null, primary key     |
| `title`           | string         | not null                  |
| `user_id`         | integer        | not null                  |
| `album_id`        | integer        |                           |
| `genre`           | string         |                           |
| `duration`        | integer        | not null                  |
| `description`     | text           |                           |
| `play_count`      | integer        | not null                  |
| `like_count`      | integer        | not null                  |
| `repost_count`    | integer        | not null                  |
| `created_at`      | datetime       | not null                  |
| `updated_at`      | datetime       | not null                  |
<br />

## `albums`
| **column name**   | **data type**  | **details**               |
|-------------------|----------------|---------------------------|
| `id`              | integer        | not null, primary key     |
| `title`           | string         | not null                  |
| `user_id`         | integer        | not null                  |
| `description`     | text           |                           |
| `created_at`      | datetime       | not null                  |
| `updated_at`      | datetime       | not null                  |
<br />

## `playlists`
| **column name**     | **data type**  | **details**                    |
|---------------------|----------------|--------------------------------|
| `id`                | integer        | not null, primary key          |
| `user_id`           | integer        | not null                       |
| `title`             | string         | not null                       |
| `created_at`        | datetime       | not null                       |
| `updated_at`        | datetime       | not null                       |
<br />

## `follows (join table??)`
| **column name**     | **data type**  | **details**                                   |
|---------------------|----------------|-----------------------------------------------|
| `id`                | integer        | not null, primary key                         |
| `follower_id`       | integer        | not null, indexed, unique pair on followed_id |
| `followed_id`       | integer        | not null, indexed, unique pair on follower_id |
| `created_at`        | datetime       | not null                                      |
| `updated_at`        | datetime       | not null                                      |
<br />

## `reposts`
| **column name**     | **data type**  | **details**                    |
|---------------------|----------------|--------------------------------|
| `id`                | integer        | not null, primary key          |
| `user_id`           | integer        | not null                       |
| `track_id`          | text           | not null                       |
| `created_at`        | datetime       | not null                       |
| `updated_at`        | datetime       | not null                       |
<br />

## `comments`
| **column name**     | **data type**  | **details**                    |
|---------------------|----------------|--------------------------------|
| `id`                | integer        | not null, primary key          |
| `user_id`           | integer        | not null                       |
| `body`              | text           | not null                       |
| `parent_comment_id` | integer        |                                |
| `created_at`        | datetime       | not null                       |
| `updated_at`        | datetime       | not null                       |
<br />

## `track_likes (join table, polymorphic for track and album likes??)`
| **column name**   | **data type**  | **details**                                |
|-------------------|----------------|--------------------------------------------|
| `id`              | integer        | not null, primary key                      |
| `user_id`         | integer        | not null, indexed, unique pair on track_id |
| `track_id`        | integer        | not null, indexed, unique pair on user_id  |
| `created_at`      | datetime       | not null                                   |
| `updated_at`      | datetime       | not null                                   |
<br />

## `user_playlist_tracks (join table)`
| **column name**     | **data type**  | **details**                    |
|---------------------|----------------|--------------------------------|
| `id`                | integer        | not null, primary key          |
| `playlist_id`       | integer        | not null                       |
| `track_id`          | integer        | not null                       |
| `created_at`        | datetime       | not null                       |
| `updated_at`        | datetime       | not null                       |
<br />

