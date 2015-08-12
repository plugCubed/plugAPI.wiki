### activatePlaylist(playlistID[, callback])

Activate a playlist by ID.

***

### Parameters

##### playlistID *<small>number</small>*

The ID of the playlist to activate.

##### callback *<small>function (optional)</small>*

Callback function to be called with data from server.

***

### Returns

`true` if request queued; otherwise `false`

***

### Example
```javascript
// Activate playlist with ID 123456789
bot.activatePlaylist(123456789);
```