Components:
* `Root`
    * `App`
        * `HeaderNav`
        * (main components below)
        * `Footer`

Routes:
* `/`
    * `Home`
    * `/#featured-stories`
        * `FeaturedStoriesIndex`
        * `FeaturedStoriesItem`
    * `/#top-songs`
        * `TopSongsIndex`
        * `TopSongsItem`
    * `/#community`
        * `UserList`
        * `UserListItem`
* `/login`
    * `SessionForm`
    * `LoginFormContainer`
* `/signup`
    * `SessionForm`
    * `SignupFormContainer`
* `/:songName`
    * `SongHeader`
    * `Lyric`
    * `AnnotationSidebar`
    * `SongInfoSidebar`
    * `CommentsList`
    * `CommentsListItem`
* `/users/:userName`
    * `UserProfile`
    * `UserContributions`
* `/new`
    * `SongForm`
    * `NewSongContainer`
* `/:songName/edit`
    * `SongForm`
    * `EditSongContainer`