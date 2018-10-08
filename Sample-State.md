# Sample State
```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "John",
        email: "john_c@gmail.com",
        password_digest: "feiwqp5432jpo4",
        session_token: "irwejpf43jrp",
        created_at: Tue Mar 24 2015 17:00:00 GMT-0700,
        updated_at: Tue Mar 24 2015 17:00:00 GMT-0700
      },
      2: {
        id: 2,
        username: "Mozart"
        email: "w.mozart@gmail.com",
        password_digest: "feiwqp5432j7og",
        session_token: "irwejpf43jr3",
        created_at: Tue Mar 24 2015 17:00:00 GMT-0700,
        updated_at: Tue Mar 24 2015 17:00:00 GMT-0700
      }
    },
    songs: {
      1: {
        id: 1,
        title: "4'33",
        release_date: 1952,
        album_id: null,
        created_at: Tue Mar 24 2015 17:00:00 GMT-0700,
        updated_at: Tue Mar 24 2015 17:00:00 GMT-0700
      },
      2: {
        id: 2,
        title: "Ride of the Valkyries",
        release_date: 13 August 1876,
        album_id: 1,
        created_at: Tue Mar 24 2015 17:00:00 GMT-0700,
        updated_at: Tue Mar 24 2015 17:00:00 GMT-0700
      }
    },
    albums: {
      1: {
        id: 1,
        title: "Der Ring des Nibelungen",
        release_date: 13 August 1876,
        created_at: Tue Mar 24 2015 17:00:00 GMT-0700,
        updated_at: Tue Mar 24 2015 17:00:00 GMT-0700
      }
    },
    artists: {
      1: {
        id: 1,
        first_name: "John",
        last_name: "Cage",
        created_at: Tue Mar 24 2015 17:00:00 GMT-0700,
        updated_at: Tue Mar 24 2015 17:00:00 GMT-0700
      },
      2: {
        id: 2,
        first_name: "Richard",
        last_name: "Wagner",
        created_at: Tue Mar 24 2015 17:00:00 GMT-0700,
        updated_at: Tue Mar 24 2015 17:00:00 GMT-0700
      }
    },
    contributions: {
      1: {
        id: 1,
        artist_id: 1,
        song_id: 1,
        created_at: Tue Mar 24 2015 17:00:00 GMT-0700,
        updated_at: Tue Mar 24 2015 17:00:00 GMT-0700
      },
      2: {
        id: 2,
        artist_id: 2,
        song_id: 2,
        created_at: Tue Mar 24 2015 17:00:00 GMT-0700,
        updated_at: Tue Mar 24 2015 17:00:00 GMT-0700
      }
    },
    commentss {
      1: {
        id: 1,
        song_id: 1,
        commentor_id: 1,
        parent_id: null,
        body: "great song",
        created_at: Tue Mar 24 2015 17:00:00 GMT-0700,
        updated_at: Tue Mar 24 2015 17:00:00 GMT-0700
      }
      2: {
        id: 2,
        song_id: 1,
        commentor_id: 2,
        parent_id: 1,
        body: "What even is this?"
        created_at: Tue Mar 24 2015 17:00:00 GMT-0700,
        updated_at: Tue Mar 24 2015 17:00:00 GMT-0700
      }
    }
  }
}
```
