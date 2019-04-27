```js
{
  entities: {
    users: {
      72: {
        id: 72,
        name: "John Smith",
        username: "King John",
        email: "Johnnyboi645@gmail.com"
        imgUrl: "http://img.timeinc.net/time/photoessays/2011/100toys_51-100/100toys95.jpg"
      },
      945: {
        id: 945,
        name: "Roberto White",
        username: "Stranger Danger",
        email: "ilikebikes@hotmail.com"
        imgUrl: "http://db33e3i4bc7pr.cloudfront.net/image_assets/diabeticconnect/000/038/590/1000x550.jpg"
      },
      6: {
        id: 6,
        name: "Samantha Kite",
        username: "floppitywoppity",
        email: "musiclover@gmail.com.com"
        imgUrl: "http://www.clker.com/cliparts/I/k/Q/d/M/l/green-heart-hi.png"
      }
    },
    artists: {
      289: {
        id: 289,
        artistName: "070 Shake",
        imgUrl: "https://i.imgur.com/MBwfCX1.jpg"
      },
      120: {
        id: 120
        artistName: "Four Tet"
        imgUrl: "https://i.guim.co.uk/img/static/sys-images/Guardian/Pix/pictures/2015/7/10/1436531251032/1c679f39-a5cb-4425-b8ec-162f11554b86-2060x1236.jpeg?width=300&quality=85&auto=format&fit=max&s=899b4e0209f9f4dbb336b4f119d30af6"
      },
      684: {
        id: 684
        artistName: "Steve Lacy"
        imgUrl: "https://media.ntslive.co.uk/crop/770x770/edc8580d-0421-491a-8359-37930a3cfa1c_1510790400.png"
      }
    },
    albums: {
      8069: {
        id: 8069,
        title: "N Side",
        artistId: 684,
        imgUrl: "https://video-images.vice.com/articles/5cb08a8cf0a47a0007507964/lede/1555073856747-steve-lacy-n-side-1554758114-compressed.jpeg?crop=1xw%3A1xh%3Bcenter%2Ccenter&resize=650%3A*&output-quality=55"
      },
      2076: {
        id: 2076,
        title: "Teenage Birdsong",
        artistId: 120,
        imgUrl: "https://f4.bcbits.com/img/a0563333663_10.jpg"
      },
      6347: {
        id: 6347,
        title: "Nice To Have",
        artistId: 289,
        imgUrl: "https://sslf.ulximg.com/image/750x750/cover/1555011446_8035b44650d44c3d4e5864d317bd2c16.jpg/4f5053be5ddb8c96e9c735ce2d40300d/1555011446_974a81d70a23091f449b7f2edfdfe162.jpg"
      }
    },
    songs: {
      20578: {
        id: 20578,
        title: "N Side",
        albumId: 8069,
        songUrl: "https://samplewebsite.com/20578"
      },
      10573: {
        id: 10573,
        title: "Teenage Birdsong",
        albumId: 8069,
        songUrl: "https://samplewebsite.com/10573"
      },
      17578: {
        id: 17578,
        title: "Nice To Have",
        albumId: 8069,
        songUrl: "https://samplewebsite.com/17578"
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