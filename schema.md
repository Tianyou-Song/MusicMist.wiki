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

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

```ruby
has_many :uploaded_songs,
  foreign_key:  :uploader_id,
  class_name: "Song" 

has_many :albums,
  foreign_key:  :uploader_id,
  class_name: "Album" 

has_many :comments,
  foreign_key: :commenter_id,
  class_name: "Comment"
```
  


## songs 

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| `id`           | integer   | not null, primary key |
| `title`        | string    | not null, indexed     |
| `release_date` | datetime  | indexed               |
| `album_id`     | integer   | indexed, foreign key  |
| `uploader_id`  | integer   | indexed, foreign key  |
| `created_at`   | datetime  | not null              |
| `updated_at`   | datetime  | not null              |

* index on `title`
* index on `release_date`
* index on `album_id`
* index on `uploader_id`


```ruby
belogns_to :uploader,
  foreign_key:  :uploader_id,
  class_name: "User" 

belogns_to :album,
  foreign_key: :album_id,
  class_name: "Album"

has_many :comments,
  foreign_key: :song_id,
  class_name: "Comment"

has_many :contributions,
  foreigh_key: :song_id,
  class_name: "Contribution" 

has_many :artists,
  through: :contributions,
  source: :artists
```


## albums 

| column name    | data type | details                        |
|----------------|-----------|--------------------------------|
| `id`           | integer   | not null, primary key          |
| `title`        | string    | not null, indexed              |
| `release_date` | datetime  | indexed                        |
| `creator_id`   | integer   | not null, indexed, foreign key |
| `created_at`   | datetime  | not null                       |
| `updated_at`   | datetime  | not null                       |

* index on `title`
* index on `release_date`
* index on `creator_id` 

```ruby
belogns_to :creator,
  foreign_key:  :creator_id,
  class_name: "User" 

has_many :songs,
  foreign_key: :album_id,
  class_name: "Song"

has_many :artists,
  through: :songs,
  source: :artists
```


## artists 

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `name`       | string    | not null, indexed              |
| `creator_id` | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* index on `name`
* index on `creator_id`

```ruby
belogns_to :creator,
  foreign_key:  :creator_id,
  class_name: "User" 

has_many :contributions,
  foreign_key: :artist_id,
  class_name: "Contribution"

has_many :songs,
  through: :contributions,
  source: :songs
```



## contributions 

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `artist_id`  | integer   | not null, indexed, foreign key |
| `song_id`    | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* index on `[artist_id, song_id], unique: true`
* index on `song_id`

```ruby
belogns_to :artist,
  foreign_key:  :artist_id,
  class_name: "Artist" 

belogns_to :song,
  foreign_key: :song_id,
  class_name: "Song"
```


## comments 

| column name    | data type | details                        |
|----------------|-----------|--------------------------------|
| `id`           | integer   | not null, primary key          |
| `song_id`      | integer   | not null, indexed, foreign key |
| `commenter_id` | integer   | not null, indexed, foreign key |
| `parent_id`    | integer   | indexed, foreign key           |
| `body`         | text      | not null                       |
| `created_at`   | datetime  | not null                       |
| `updated_at`   | datetime  | not null                       |

* index on `song_id`
* index on `commentor_id`
* index on `parent_id`

```ruby
belogns_to :song,
  foreign_key:  :song_id,
  class_name: "Song" 

belogns_to :commenter,
  foreigh_key: :commenter_id,
  class_name: "User"

belogns_to :comment,
  foreign_key: :parent_id,
  class_name: "Comment"

has_many :comments,
  foreign_key: :parent_id,
  class_name: "Comment"
```