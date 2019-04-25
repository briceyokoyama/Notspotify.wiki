# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `name`            | string    | not null                  |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |         
| `img_url`         | string    | not null                  |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
  
## `artists`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `artist_name`        | string    | not null, indexed, unique      |
| `img_url`            | string    | not null                       |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ index on `artist_name, unique: true`
  
## `albums`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `title`           | string    | not null, indexed              |         
| `artist_id`       | integer   | not null, indexed, foreign key |         
| `img_url`         | string    | not null                       |         
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `artist_id` references `artists`
+ index on `artist_id`
+ index on `title`

## `songs`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `title`           | string    | not null, indexed              |
| `album_id`        | integer   | not null, indexed, foreign key |
| `song_url`        | string    | not null                       |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `album_id` references `albums`  
+ index on `title`
+ index on `album_id`

## `playlists`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `title`           | string    | not null                       |
| `user_id`         | integer   | not null, indexed, foreign key | 
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`
+ index on `user_id`

## `playlist_songs`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `playlist_id`     | integer   | not null, indexed, foreign key |
| `song_id`         | integer   | not null, indexed, foreign key | 
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `playlist_id` references `playlists`
+ `song_id` references `songs`
+ index on `playlist_id`
+ index on `song_id`

## `playlist_followers`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `playlist_id`     | integer   | not null, indexed, foreign key |
| `user_id`         | integer   | not null, indexed, foreign key | 
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `playlist_id` references `playlists`
+ `user_id` references `users`
+ index on `playlist_id`
+ index on `user_id`

## `user_followers`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `follower_id`     | integer   | not null, indexed, foreign key | 
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `follower_id` references `users`
+ `user_id` references `users`
+ index on `user_id`
+ index on `follower_id`