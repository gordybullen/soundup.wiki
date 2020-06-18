```js
{
  entities: {
    tracks: {
      1: {
        id: 1,
        userId: 37,
        albumId: 1,
        title: "Jamming",
        description: "life is worth much more than gold",
        playCount: 400,
        commentIds: [1, 2, 3],
        likerIds: [23, 37],
        reposterIds: [23]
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
        trackIds: [1],
        likedTrackIds: [1, 2, 3],
        commentIds: [4, 5, 6],
        repostedTrackIds: [],
        followingIds: [1, 2, 3],
        followerIds: [1, 2, 3]
      }
    },
    albums: {
      1: {
        id: 1,
        user_id: 37,
        title: "Exodus",
        description: "vibin",
        trackIds: [1],
      }
    },
    playlists: {
      1: {
        id: 1,
        user_id: 23,
        title: "Jams",
        userPlaylistTracks: [1, 6, 25]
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