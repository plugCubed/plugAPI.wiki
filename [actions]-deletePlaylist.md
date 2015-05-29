### deletePlaylist(pid[, callback])

Delete a playlist by ID.

***

### Parameters

##### pid *<small>string</small>*

The ID of the playlist to delete.

##### callback *<small>function (optional)</small>*

Callback function to be called with data from server.

***

### Returns

`true` if request queued; otherwise `false`

***

### Example
```javascript
// Delete a playlist with ID 123456
bot.deletePlaylist('123456');
```