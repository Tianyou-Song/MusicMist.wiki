# Sample State
```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "John",
        email: "john_c@gmail.com"
      },
      2: {
        id: 2,
        username: "Mozart"
        email: "w.mozart@gmail.com"
      }
    },
    songs: {
      1: {
        id: 1,
        title: "4'33",
        release_date: 1952,
        album_id: null,
        uploader_id: 1,
        artists: [ 1 ]
      },
      2: {
        id: 2,
        title: "Ride of the Valkyries",
        release_date: 13 August 1876,
        album_id: 1,
        uploader_id: 2,
        artists: [ 2 ]
      }
    },
    albums: {
      1: {
        id: 1,
        title: "Der Ring des Nibelungen",
        release_date: 13 August 1876,
        creator_id: 2
      }
    },
    artists: {
      1: {
        id: 1,
        name: "John Cage",
        creator_id: 1,
        songs: [ 1 ]
      },
      2: {
        id: 2,
        name: "Richard Wagner",
        creator_id: 2,
        songs: [ 2 ]
      }
    },
    contributions: {
      1: {
        id: 1,
        artist_id: 1,
        song_id: 1
      },
      2: {
        id: 2,
        artist_id: 2,
        song_id: 2
      }
    },
    comments {
      1: {
        id: 1,
        song_id: 1,
        commentor_id: 1,
        parent_id: null,
        body: "great song"
      }
      2: {
        id: 2,
        song_id: 1,
        commentor_id: 2,
        parent_id: 1,
        body: "What even is this?"
      }
    }
  }
}
```
