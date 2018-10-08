# Database Schema 

## users 

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |


## songs 

| column name    | data type | details              |
|----------------|-----------|----------------------|
| `id`           | integer   | not null, primary key|
| `title`        | string    | not null, indexed    |
| `release_date` | datetime  |                      |
| `album_id`     | integer   | indexed, foreign key |
| `created_at`   | datetime  | not null             |
| `updated_at`   | datetime  | not null             |


## albums 

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| `id`           | integer   | not null, primary key |
| `title`        | string    | not null, indexed     |
| `release_date` | datetime  | not null, indexed     |
| `created_at`   | datetime  | not null              |
| `updated_at`   | datetime  | not null              |


## artists 

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `first_name` | string    | not null, indexed     |
| `last_name`  | string    | not null, indexed     |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |


## contributions 

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `artist_id`  | integer   | not null, indexed, foreign key |
| `song_id`    | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* index on `[artist_id, song_id], unique: true`


## comments 

| column name    | data type | details                        |
|----------------|-----------|--------------------------------|
| `id`           | integer   | not null, primary key          |
| `song_id`      | integer   | not null, foreign key, indexed |
| `commentor_id` | integer   | not null, foreign key, indexed |
| `parent_id`    | integer   | foreign key, indexed           |
| `body`         | text      | not null                       |
| `created_at`   | datetime  | not null                       |
| `updated_at`   | datetime  | not null                       |