# Frontend Routes 

## organization
* `Root` 
  * `App` 
    * `NavBar` 
    * `Main`
    * `Footer`

## main

* `/` 
  * `Splash` 
* `/login` 
  * `SessionForm` 
* `/signup` 
  * `SessionForm` 

* `/users/:userId` 
  * `ProfileComponent `
  * `UploadIndex`
    * `UploadIndexItem`

* `/songs/:songId`
  * `SongShow`
* `/songs/new` 
  * `SongForm`
* `/songs/:songId/edit` 
  * `SongForm`

* `/albums/:albumId` 
  * `AlbumShow`
* `/albums/new` 
  * `AlbumForm`
* `/albums/:albumId/edit` 
  * `AlbumForm`

* `/artists/:artistId` 
  * `ArtistShow`
* `/artists/new` 
  * `ArtistForm`
* `/artists/:artistId/edit` 
  * `ArtistForm`

## footer 
* `/player` 
  * `MusicPlayer`