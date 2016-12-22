### getActivePlaylist([callback])

Returns the active playlist.

***

### Parameters

##### callback *<small>function (optional)</small>*

Callback function to be called with data (Playlist `Object` if there's an active playlist; otherwise `null`) from server.

***

### Returns

`null`

***

### Example
```javascript
// Get active playlist
bot.getActivePlaylist();

// If there's an active playlist
{
      "active": true,
      "count": 10,
      "id": 123456,
      "name": "My Active Playlist."
}
// Otherwise
null
```