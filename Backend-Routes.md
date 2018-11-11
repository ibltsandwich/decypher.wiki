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
* `GET /api/albums` - retrieves list of artist's albums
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