```js
{
  entities: {
    tracks: {
      1: {
        id: 1,
        userId: 37,
        title: "Jamming",
        description: "life is worth much more than gold",
        playCount: 400,
        commentCount: 3,
        likeCount: 10,
        repostCount: 4
      },
      42: {
        id: 42,
        userId: 50,
        title: "On Top feat. T.Shirt",
        description: "I want the top",
        playCount: 123,
        commentCount: 5,
        likeCount: 16,
        repostCount: 2
      }
    },
    users: {
      23: {
        id: 23,
        username: "jbock",
        email: "jbock@gmail.com",
        trackIds: [],
        likedTrackIds: [1, 2, 3],
        commentIds: [1, 2, 3],
        repostedTrackIds: [12, 37],
        followingIds: [1, 2, 3],
        followerIds: [1, 2, 3]
      },
      37: {
        id: 37,
        username: "bmarley",
        email: "3lilbirds@gmail.com",
        followerCount: 2000,
        trackCount: 12
      }
    },
    playlists: {
      1: {
        id: 1,
        user_id: 23,
        title: "Jams",
        userPlaylistTracks: [1, 6, 25]
      },
      2: {
        id: 2,
        user_id: 37,
        title: "Exodus",
        userPlaylistTracks: [1]
      }
    },
    comments: {
      3: {
        id: 3,
        userId: 23,
        trackId: 1,
        body: "this my fav of all time"
      }
    }
    likes: {
      1: {
        id: 3,
        userId: 23,
        trackId: 1,
      },
      2: {
        id: 6,
        userId: 50,
        trackId: 25,
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    trackForm: ["Track title cannot be blank"]
  },
  session: { currentUserId: 37 }
}
```