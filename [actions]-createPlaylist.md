### createPlaylist(name[, callback])

Create a new playlist.

***

### Parameters

##### name *<small>string</small>*

The name of the new playlist.

##### callback *<small>function (optional)</small>*

Callback function to be called with data from server.

***

### Returns

`true` if request queued; otherwise `false`

***

### Example
```javascript
// Create a new playlist
bot.createPlaylist('My new Playlist');
```