### shufflePlaylist(pid[, callback])

Shuffle a playlist.

***

### Parameters

##### pid *<small>number</small>*

ID of the playlist to shuffle.

##### callback *<small>fcuntion (optional)</small>*

Callback function to be called with data from server.

***

### Returns

`true` if request queued; otherwise `false`

***

### Example
```javascript
// Shuffle playlist with ID 123456
bot.shufflePlaylist('123456');
```