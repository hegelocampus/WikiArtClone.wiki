```jsonc
{
  entities: {
    users: {
      42: {
        id: 42,
        username: "you_tell_me",
        albums: [41, 87, 33]
      },
      3: {
        id: 3,
        username: "someone",
      }
    },
    albums: {
      41: {
        id: 41,
        name: "favorites",
        user_id: 42,
        artwork_ids: [1, 2, 3, 4],
      },
      87: {
        id: 87,
        name: "Cool Art",
        user_id: 42,
        artwork_ids: [82, 49, 55, 18],
      },
    }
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
      35: {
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
        artworks: [1, 2, 3],
      }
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
      1: {
        id: 1,
        title: "Bird Singing in the Moonlight",
        date: '1939',
        artistId: 35,
      },
      2: {
        id: 2,
        artistId: 35,
        title: "Surf and Bird",
        date: '1940',
      },
      3: {
        id: 3,
        artistId: 35,
        title: "Chalice",
        date: '1941',
        relatedArtworkIds: [10, 11]
      },
      10: {
        id: 10,
        artistId: 40,
        title: "Big Self-Portrait",
        date: '1968'
      },
      11: {
        id: 11,
        artistId: 29,
        title: "Abstraction",
        date: '1999'
      }
      12: {
        id: 12,
        artistId: 83,
        title: "Labastide du Vert - Morning Effect",
        date: '1900'
      },
    },
    artworkSelectors: {
      media: {
        30: {
          id: 30,
          name: "plaster"
        }
      }
    }
    artistSelectors: {
      nationality: {
        30: {
          id: 30,
          name: "swedish"
        },
        22: {
          id: 22,
          name: "icelandic"
        }
      },
      movement: {
        30: {
          id: 30,
          name: "junk_art",
        },
        22, {
          id: 22,
          name: "cubism"
        }
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    form: ["please include an artist name"]
  },
  session: { currentUserId: 25 }
}
