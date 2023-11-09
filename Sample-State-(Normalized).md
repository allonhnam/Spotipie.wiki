```javascript
{
entities: {
  users: {
    1: {
      id: 1,
      name: 'Luffy'
      }
    },
  playlists: {
      11: {
        playlistId: 11,
        userId: 1,
        name: "Luffy's List"
      }
    },
  artists: {
      1: {
        artistId: 1,
        name: "Le Sserafim",
        genre: "Korean Pop"
      }
  },
  albums: {
      11: {
        albumId: 11,
        artistId: 1,
        name: "Perfect Night",
        release_date: "2023-11-04"
      }
  },
  tracks: {
      4: {
        trackId: 4,
        albumId: 11,
        name: "Perfect Night",
        duration: "2:39"
      },
  }
 },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect login information."]
  },
  session: { currentUserID: 7 }
}

```
