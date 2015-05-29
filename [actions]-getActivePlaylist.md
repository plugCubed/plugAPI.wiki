### getActivePlaylist()

Returns the active playlist.

***

### Returns

Playlist `Object` if there's an active playlist ; otherwise `null`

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