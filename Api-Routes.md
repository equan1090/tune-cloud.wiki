## Add a song
* GET /api/songs/:songId
* POST /api/songs

## Create an album
* GET /api/album/:albumId
* POST /api/album

## Add song to album
* GET /api/album/:albumId/songs  (This will get all songs in an album)
* POST /api/album/:albumId/songs  (This will add a song to an album)
* DELETE /api/album/:albumId/songs/:songId (This will delete a specific song from an album)


/api/user/:userId/album/:albumId/:songId
