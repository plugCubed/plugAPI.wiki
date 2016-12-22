### getPlaylists([callback])

Retrieve all playlists.

***

### Parameters

##### callback *<small>function (optional)</small>*

Callback function to be called with data (`Array`) from server.

***

### Returns
`true` if request queued; otherwise `false`

***

### Example
```javascript
// Retrieve all playlists
bot.getPlaylists();
/*
{
 "active": true,
 "count": 183,
 "id": 123456,
 "name": "My Active Playlist."
}
{
 "active": false,
 "count": 12,
 "id": 1234567,
 "name": "My Inactive Playlist."
}
*/
```