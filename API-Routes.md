This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## User Authentication
* Users can sign up for a new account through a modal.
  * `POST /api/users`

* Users can log in to an existing account through a modal.
  * `POST /api/session`

* A user who is currently logged in can choose to log out.
  * `DELETE /api/session`

## Songs
* Any user can view all Songs. A logged in user can post songs, update song details for songs they have created, and delete songs they have created without causing a refresh/redirect.
  * `GET /api/songs`
  * `GET /api/songs/:id`
  * `POST /api/songs`
  * `PUT /api/songs/:id`
  * `DELETE /api/songs/:id`

## Playlists
* Any user can view all playlists. A logged in user can create a playlist, add or remove songs to/from the playlist, update the playlist name, and delete the playlist without causing a refresh/redirect
  * `GET /api/playlists
  * `GET /api/playlists/:id`
  * `POST /api/playlists`
  * `PUT /api/playlists/:id`
  * `PUT /api/playlists/addSong`
  * `PUT /api/playlists/removeSong`
  * `DELETE /api/playlists/:id`


## Likes
* Any logged in user can add a song or playlist to their list of likes
  * `POST /api/likes/song`
  * `DELETE /api/likes/song`
  * `POST /api/likes/playlist`
  * `DELETE /api/likes/playlist`
