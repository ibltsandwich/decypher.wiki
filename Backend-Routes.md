## HTML: 
* `GET /`: `StaticPagesController#root`


## API Endpoints
### `users`
* `GET /api/users` - retrieves list of all users
* `GET /api/users/:id` - retrieves a single user
* `POST /api/users` - creates new user

### `artists`
* `GET /api/artists` - retrieves list of artists
* `GET /api/artists/:id` - retrieve single artist
* `POST /api/artists` - create a new artist
* `PATCH /api/artists/:id` - edit artist
* `DELETE /api/artists/:id` - delete artist

### `albums`
* `GET /api/albums` - retrieves list of all albums
* `GET /api/albums/:id` - retrieve single album
* `POST /api/albums` - create a new album
* `PATCH /api/albums/:id` - edit album
* `DELETE /api/albums/:id` - delete album

### `songs`
* `GET /api/songs` - retrieves list of songs
* `GET /api/songs/:id` - retrieve single song
* `POST /api/songs` - create a new song
* `PATCH /api/songs/:id` - edit song
* `DELETE /api/songs/:id` - delete song

### `lyrics`
* `GET /api/songs/:id/lyrics/:id` - retrieve single song's lyrics
* `POST /api/songs/:id/lyrics` - create new lyrics for a song
* `PATCH /api/songs/:id/lyrics/:id` - edit a song's lyrics
* `DELETE /api/songs/:id/lyrics/:id` - delete a song's lyrics

### `annotations`
* `GET /api/lyrics/:id/annotations/:id` - retrieve single annotation for a segment of lyrics
* `POST /api/lyrics/:id/annotations` - create annotation
* `PATCH /api/lyrics/:id/annotations/:id` - edit annotation
* `DELETE /api/lyrics/:id/annotations/:id` - delete annotation

### `comments`
* `GET /api/songs/:id/comments` - retrieve all comments for a song
* `GET /api/annotations/:id/comments` - retrieve all comments for an annotation
* `POST /api/songs/:id/comments` - post comment to song page
* `POST /api/annotations/:id/comments` - post comment to annotation
* `DELETE /api/songs/:id/comments/:id` - delete song page comment
* `DELETE /api/annotations/:id/comments/:id` - delete annotation comment

### `upvotes`
* `GET /api/annotations/:id/upvotes` - retrieve all upvotes for a song
* `GET /api/comments/:id/upvotes` - retrieve all upvotes for an annotation
* `POST /api/annotations/:id/upvotes` - upvote/downvote an annotation
* `POST /api/comments/:id/upvotes` - upvote/downvote a comment