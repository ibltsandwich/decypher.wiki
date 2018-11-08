    {
        entities: {
          artists: {
                 5: {
                      id: 5,
                      name: "Banana Man"
                    }
                   }
           albums: {
                 2: {
                      id: 2,
                      name: "Banana Album",
                      artistId: 5
                    }
                   }
            songs: {
                 1: {
                      id: 1,
                      title: "Banana DooWop",
                      artistId: 5,
                      albumId: 2
                    }
                   }
           lyrics: {
                 1: {
                      id: 1,
                      body: "sample lyrics
                      ba na na ba na na,
                      doo doo doo dee doo",
                      songId: 5,
                    },
      annotations: {
                 1: {
                      id: 1,
                      body: "this singer likes bananas",
                      userId: 4,
                      lyricId: 1          
                    }
                 2: {
                      id: 2,
                      body: "It is his duty to make people aware of the dangers of bananas through his music",
                      userId: 3,
                      lyricId: 1
                    }
                 3: {
                      id: 3,
                      body: "These are just sample lyrics",
                      userId: 8,
                      lyricId: 1
                   },
            users: {
                 3: {
                      id: 3,
                      username: "im_a_rap_genius",
                    },
                 4: {
                      id: 4,
                      username: "turnDownForHwat",
                    }
                   }
                 8: {
                      id: 8,
                      username: "im_a_mod",
                    }
                11: {
                      id: 11,
                      username: "trueBanana",
                    }
                15: {
                      id: 15,
                      username: "fakeBanana",
                    }
                   }
                  },
        comments: {
                1: {
                     id: 1,
                     body: "He's not a true banana",
                     userId: 11
                   }
                2: {
                     id: 2,
                     body: "this is NOT a song aboutt bananas!"
                     userId: 15
                   }
                  }
         upvotes: {
                1: {
                     userId: 15
                     annotationId: 1
                   }
                  }
    }