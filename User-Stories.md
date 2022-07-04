# Users 
#### CREATE: 
- As a new user:
  * I would like to be able to to sign up 

#### READ: 
- As any user:
    * I want to be able to see all other users profile pages to see the music they have posted, put into a playlist, or liked.

#### UPDATE: 
- As any user: 
    * I can update my account and profile information 


# Songs
#### CREATE: 
- As a logged in user:
    * I want to be able to create or upload a song to the SongSpot platform
    * I expect to the new song modal form to appear after clicking on the upload link located in the navbar


#### READ: 
- As a logged out or logged in user:
    * I want to be able to see any song's specific details page
    * I expect to see the artist, genre, number of likes, and an audio player bar allowing me to listen to the track


#### UPDATE: 
- As a logged in user:
    * I want to be able to edit the song details if I created that specific song
    * I expect to see an 'edit song' button allowing the song edit modal form to appear that pre-populates with the song's info
    * After making the appropriate changes and hitting submit, the song's info will be updated

#### DELETE
- As a logged in user:
  * I want to be able to delete any of the songs I have created
  * I expect there to be a delete button to delete the song and its information when on it's respective page
  * Upon clicking the delete button, I expect all of its related information to be deleted.

# Playlists
#### CREATE
- As a logged in user:
  * I want to be able to create a new playlist from which I can add/remove songs
  * I expect a 'new playlist' button to appear when on the playlists page
  * After clicking the new playlist button, I expect a modal form to appear allowing me to choose a name and create the playlist

#### READ
- As a logged in or logged out user:
  * I want to be able to see the individual pages for all playlists
  * I expect to see the name of the playlist, the creator and an audio player bar allowing me to listen to the tracks on the playlist
  * I expect to see all of the tracks in the playlists located below the audio player with song details and user action buttons

#### UPDATE
- When I am logged in as the owner of a playlist:
  * I want to edit the name of the playlist
    * I expect to see an 'edit playlist' button allowing the playlist edit modal form to appear that pre-populates with the playlist's name
    * After making the appropriate changes and hitting submit, the playlist's name will be updated
  * I want to be able to add and remove songs from the playlist
    * When viewing a single song's page or another playlist, I expect to see an plus sign button.
    * Upon clicking, a dropdown menu will appear with the logged in user's created playlists. Selecting one will add the song to the playlist
    * When viewing the playlist's page, all songs will have a garbage can button.
    * Upon clicking, the song will be removed from the playlist

#### DELETE
- When I am logged in as the owner of a playlist:
  * I want to be able to delete any of the playlists I have created
  * I expect there to be a delete button to delete the playlist on the specific playlist's page 
  * Upon clicking the delete button, I expect the playlist to be deleted and all songs to be removed from it

# Likes
#### CREATE
- As a logged in user:
  * I want to be able to create a like for a song or playlist
  * I expect to find a green unfilled heart when viewing a single song or playlists page. On the playlists page, I expect to see the heart button next to each single song as well.
  * Upon clicking on the heart, I expect the like to be created and the heart to turn a solid green color.

#### READ
- As a logged in user:
  * I want to be able to read my list of liked songs/playlists on my profile page and see other users lists of likes on their profile pages

#### DELETE
- As a logged in user of any kind:
  * I want to be able to delete a like for a song or playlist
  * I expect to find a solid green heart when viewing a single song or playlists page. On the playlists page, I expect to see the heart button next to each single song as well.
  * Upon clicking on the heart, I expect the like to be removed and the solid green heart to be filled white with a green border.