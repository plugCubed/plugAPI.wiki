### plyalistMoveMedia(playlistID, songID, before_songID[, callback])

Move one or multiple song(s) in a playlist before an another song.

***

### Parameters

##### playlistID *<small>string</small>*

The ID of the playlist to manage.

##### songID *<small>string</small>* | *<small>array[string]</small>*

The ID(s) of the song(s) to move.

##### before_songID *<small>string</small>*

The ID of the song before the new index.

##### callback *<small>function (optional)</small>*

Callback function to be called with data from server.

***

### Returns

`true` if request queued; otherwise `false`

***

### Example
```javascript
// Move song with ID abcdef in playlist with ID 123456789 before song with ID uwvxyz
bot.playlistMoveMedia('123456789', 'abcdef', 'uvwxyz');

// Move songs with IDs abcdef, ghijkl, mnopqr in playlist with ID 123456789 before song with ID uwvxyz
var songs = ['abcdef', 'ghijkl', 'mnopqr'];
bot.playlistMoveMedia('123456789', songs, 'uvwxyz');
```