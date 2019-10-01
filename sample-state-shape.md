```jsonc
{
  entities: {
    user: {
        id: 42,
        username: "you_tell_me",
    }
    artist: {
      id: 35,
      name: "morris_graves",
      born: '1910-11-28',
      died: '2001-05-05',
      nationality: "american",
      artMovement: "abstract_expressionism",
      school: "northwest_school",
      field: "painting",
      wikipedia: "/wiki/Morris_Graves",
      imgUrl: "/imgs/morris_graves_profile.jpg",
      profileCaption: "\"Morris Graves in His Leek Garden\" by Imogen Cunningham, 1973'
      artistArtworks: {
        1: {
          id: 1,
          title: "Bird Singing in the Moonlight",
          date: '1939',
          artistId: 35,
        },
        2: {
          id: 2,
          title: "Surf and Bird",
          date: '1940',
          authorId: 35,
        },
        3: {
          id: 2,
          title: "Chalice",
          date: '1941',
          authorId: 35,
        }
      },
    },
    artwork: {
      id: 2,
      title: "Chalice",
      date: '1941',
      authorId: 35,
      related-artworks: {
        10: {
          artist: {
            id: 40,
            name: chuck_close
          }
          title: "Big Self-Portrait",
          date: '1968'
        },
        11: {
          artist: {
            id: 29,
            name: "aurel_conan"
          }
          title: "Abstraction",
          date: '1999'
        }
      }
    },
    artists: {
      11: {
        id: 11,
        name: "hans_hofmann",
        nationality: "american",
        born: '1880-08-24',
        died: '1966-02-10',
        artworkCount: 100,
        imgUrl: "/imgs/hans_hofmann_profile.jpg",
      },
      25: {
        id: 25,
        name: "anne_ryan",
        nationality: "american",
        born: '1889-08-24',
        died: '1954-02-10',
        artworkCount: 26,
        imgUrl: "/imgs/anne_ryan_profile.jpg",
      },
      40: {
        id: 40,
        name: "chuck_close",
        nationality: "american",
        born: '1940-07-05',
        died: null,
        artworkCount: 26,
        imgUrl: "/imgs/anne_ryan_profile.jpg",
      },
    },
    artworks: {
      10: {
        artist: {
          id: 40,
          name: chuck_close
        }
        title: "Big Self-Portrait",
        date: '1968'
      },
      11: {
        artist: {
          id: 29,
          name: "aurel_cojan"
        }
        title: "Abstraction",
        date: '1999'
      },
      12: {
        artist: {
          id: 83,
          name: "henri_martin"
        }
        title: "Labastide du Vert - Morning Effect",
        date: '1900'
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    artistForm: ["please include an artist name"],
  },
  session: { currentUserId: 25 }
}
```