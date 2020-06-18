## Components
* Root
  * App
    * NavBar
    * (main component goes here)
    * MusicPlayer

## Routes
The following routes, defined in App, will render components between `NavBar` and `MusicPlayer`:
* /
  * Splash
* /login
  * SessionForm
* /signup
  * SessionForm
* /discover
  * TrackIndex
    * TrackIndexItem
* /users/:userId
  * ProfileComponent
  * TrackIndex
    * TrackIndexItem
* /upload
  * TrackForm
* /tracks/:trackId
  * TrackShow
    * CommentIndex
      * CommentIndexItem
* /:username/likes
  * TrackIndex
    * TrackIndexItem
* /:username/playlists
  * PlaylistShow
    * TrackIndex
      * TrackIndexItem
* /:username/following
  * FollowedIndex
    * FollowedIndexItem