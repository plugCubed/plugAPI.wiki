### getPlaylist(pid[, callback])

Returns a playlist by ID.

***

### Parameters

##### pid *<small>number</small>*

ID of the playlist to retrieve.

##### callback *<small>function (optional)</small>*

Callback function to be called with data (Playlist `Object` if playlist is found; otherwise `null`) from server.

***

### Returns

Playlist `null`

***

### Example
```javascript
// Get playlist with ID 123456
bot.getPlaylist(123456);

// If playlist is found
{
      "active": true,
      "count": 10,
      "id": 123456,
      "name": "My Playlist 123456"
}
// Otherwise
null
```