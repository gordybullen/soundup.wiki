## Components
* Root
  * App
    * Header (NavBar)
    * Layout (main component goes inside Layout)
    * Footer (MusicPlayer)

## Routes
The following routes, defined in App, will render components between `Header` and `Footer`:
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
* /:username/reposts
  * TrackIndex
    * TrackIndexItem