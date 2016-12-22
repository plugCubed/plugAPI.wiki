### getPlaylistMedias(pid[, callback])

Returns all songs in a playlist.

***

### Parameters

##### pid *<small>number</small>*

ID of the playlist to retrieve the songs from.

##### callback *<small>function (optional)</small>*

Callback function to be called with data (`Array` of songs) from server.

***

### Returns

`null`

***

### Example
```javascript
// Get songs from playlist with ID 123456
bot.getPlaylistMedias(123456);
/*
// if playlist contains song(s)
{
      "author": "An author",
      "cid": "AAAAAA-AAA",
      "duration": 150,
      "format": 1,
      "id": abcdef,
      "image": "default.jpg",
      "title": "A song title"
}
// else
{
}
*/
```