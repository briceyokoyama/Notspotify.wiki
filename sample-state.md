```js
{
  entities: {
    users: {
      72: {
        id: 72,
        name: "John Smith",
        username: "King John",
        email: "Johnnyboi645@gmail.com"
      },
      945: {
        id: 945,
        name: "Roberto White",
        username: "Stranger Danger",
        email: "ilikebikes@hotmail.com"
      },
      6: {
        id: 6,
        name: "Samantha Kite",
        username: "floppitywoppity",
        email: "musiclover@gmail.com.com"
      }
    },
    artists: {
      289: {
        id: 289,
        artistName: "070 Shake",
      },
      120: {
        id: 120
        artistName: "Four Tet"
      },
      684: {
        id: 684
        artistName: "Steve Lacy"
      }
    },
    albums: {
      8069: {
        id: 8069,
        title: "N Side",
        artistId: 684,
      },
      2076: {
        id: 2076,
        title: "Teenage Birdsong",
        artistId: 120,
      },
      6347: {
        id: 6347,
        title: "Nice To Have",
        artistId: 289,
      }
    },
    songs: {
      20578: {
        id: 20578,
        title: "N Side",
        albumId: 8069
      },
      10573: {
        id: 10573,
        title: "Teenage Birdsong",
        albumId: 8069
      },
      17578: {
        id: 17578,
        title: "Nice To Have",
        albumId: 8069
      },
    },
    playlists: {
      684: {
        id: 684,
        title: "100% Rock",
        userId: 255
      },
      4567: {
        id: 4567,
        title: "That Heat",
        userId: 675
      },
      11: {
        id: 11,
        title: "Hype Music",
        userId: 2448
      }
    },
    playlist_songs: {
      64: {
        id: 64,
        playlistId: 56,
        songId: 78
      },
      534: {
        id: 987,
        playlistId: 56,
        songId: 994
      },
      457: {
        id: 3749,
        playlistId: 56,
        songId: 393
      }
    },
    playlist_followers: {
      839: {
        id: 839,
        playlistId: 56,
        userId: 57
      }
      435: {
        id: 435,
        playlistId: 56,
        userId: 587
      }
      778: {
        id: 778,
        playlistId: 56,
        userId: 998
      }
    },
    user_followers: {
      556: {
        id: 556:
        userId: 7542,
        followerId: 442
      },
      868: {
        id: 557:
        userId: 7542,
        followerId: 533
      },
      23: {
        id: 558:
        userId: 7542,
        followerId: 754
      }
    }

  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: { currentUserId: 2785 },
  currentSong: {songId: 465}
}
```