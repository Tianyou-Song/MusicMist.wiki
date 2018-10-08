# Backend Routes 

## HTML 
* GET `/StaticPageController#root`

## API Endpoints 
### users
* GET `/api/users` -return user
* POST `/api/users` -sign up

### session
* POST `/api/session` -log in
* DELETE `/api/session` -log out

### songs 
* GET `/api/songs` -return songs filted by `data/params`
* GET `/api/songs/:id` -returns a song
* POST `/api/songs` -upload a song 
* PATCH `/api/songs/:id` -edit a song
* DELETE `/api/songs/:id` -remove a song

### albums 
* GET `/api/albums` -return albums filted by `data/params`
* GET `/api/albums/:id` -returns an album
* POST `/api/albums` -create an album 
* PATCH `/api/albums/:id` -edit an album
* DELETE `/api/albums/:id` -removes an album

### artists 
* GET `/api/artists/:id` -returns an artist
* POST `/api/artists` -create an artist 
* PATCH `/api/artists/:id` -edit an artist
* DELETE `/api/artists/:id` -removes an artist

### contributions 
* POST `/api/songs/:song_id/artists` -add an artist
* DELETE `/api/songs/:song_id/artists` -remove an artist

### comments
* POST `/api/songs/:song_id/comments` -add a comment 
* DELETE `/api/songs/:song_id/comments` -remove a comment
* POST `/api/songs/:song_id/:comment_id/comments` -add a nested comment 
* DELETE `/api/songs/:song_id/:comment_id/comments` -remove a nested comment 