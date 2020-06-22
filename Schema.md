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
* index on `:username, unique: true`
* index on `:email, unique: true`
* index on `:session_token, unique: true`
<br />

## `tracks`
| **column name**   | **data type**  | **details**                    |
|-------------------|----------------|--------------------------------|
| `id`              | integer        | not null, primary key          |
| `user_id`         | integer        | not null, indexed, foreign key |
| `title`           | string         | not null, indexed              |
| `genre`           | string         |                                |
| `duration`        | integer        | not null                       |
| `description`     | text           |                                |
| `created_at`      | datetime       | not null                       |
| `updated_at`      | datetime       | not null                       |
* `user_id` references `users`
* index on `:user_id`
* index on `:title`
* `duration` is in seconds
<br />

## `comments`
| **column name**     | **data type**  | **details**                    |
|---------------------|----------------|--------------------------------|
| `id`                | integer        | not null, primary key          |
| `track_id`          | integer        | not null, indexed, foreign key |
| `user_id`           | integer        | not null, indexed, foreign key |
| `parent_comment_id` | integer        | not null, indexed, foreign key |
| `body`              | text           | not null                       |
| `created_at`        | datetime       | not null                       |
| `updated_at`        | datetime       | not null                       |
* `track_id` references `tracks`
* `user_id` references `users`
* `parent_comment_id` references `comments`
* index on `:track_id`
* index on `:user_id`
* index on `:parent_comment_id`
<br />

## `playlists`
| **column name**     | **data type**  | **details**                    |
|---------------------|----------------|--------------------------------|
| `id`                | integer        | not null, primary key          |
| `user_id`           | integer        | not null, indexed, foreign key |
| `title`             | string         | not null, indexed              |
| `created_at`        | datetime       | not null                       |
| `updated_at`        | datetime       | not null                       |
* `user_id` references `users`
* index on `:user_id`
* index on `:title`
<br />

## `playlist_tracks (join table)`
| **column name**     | **data type**  | **details**                    |
|---------------------|----------------|--------------------------------|
| `id`                | integer        | not null, primary key          |
| `playlist_id`       | integer        | not null, indexed, foreign key |
| `track_id`          | integer        | not null, indexed, foreign key |                       
| `created_at`        | datetime       | not null                       |
| `updated_at`        | datetime       | not null                       |
* `playlist_id` references `playlists`
* `track_id` references `tracks`
* index on `[:playlist_id, :track_id], unique: true`
<br />

## `likes (join table)`
| **column name**   | **data type**  | **details**                    |
|-------------------|----------------|--------------------------------|
| `id`              | integer        | not null, primary key          |
| `user_id`         | integer        | not null, indexed, foreign key |
| `track_id`        | integer        | not null, indexed, foreign key |
| `created_at`      | datetime       | not null                       |
| `updated_at`      | datetime       | not null                       |
* `user_id` references `users`
* `track_id` references `tracks`
* index on `[:user_id, :track_id], unique: true`
<br />

## `follows (join table)`
| **column name**     | **data type**  | **details**                    |
|---------------------|----------------|--------------------------------|
| `id`                | integer        | not null, primary key          |
| `follower_id`       | integer        | not null, indexed, foreign key |
| `followed_id`       | integer        | not null, indexed, foreign key |
| `created_at`        | datetime       | not null                       |
| `updated_at`        | datetime       | not null                       |
* `follower_id` references `users`
* `followed_id` references `users`
* index on `[:follower_id, :followed_id], unique: true`
<br />

## `reposts (join table)`
| **column name**     | **data type**  | **details**                    |
|---------------------|----------------|--------------------------------|
| `id`                | integer        | not null, primary key          |
| `user_id`           | integer        | not null, indexed, foreign key |
| `track_id`          | integer        | not null, indexed, foreign key |
| `created_at`        | datetime       | not null                       |
| `updated_at`        | datetime       | not null                       |
* `user_id` references `users`
* `track_id` references `tracks`
* index on `[:user_id, :track_id], unique: true`
<br />