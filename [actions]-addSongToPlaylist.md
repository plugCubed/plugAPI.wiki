### addSongToPlaylist(playlistID, songID[, callback])

Add a song to a playlist.

***

### Parameters

##### playlistID *<small>string</small>*

The ID of the playlist to add to.

##### songID *<small>string</small>*

The ID of the song to add.

##### callback *<small>function (optional)</small>*

Callback function to be called with data from server.

***

### Returns

`true` if request queued; otherwise `false`

***

### Example
```javascript
// Add song with ID abcdef to playlist with ID 123456789
bot.addSongToPlaylist('123456789', 'abcdef');
```