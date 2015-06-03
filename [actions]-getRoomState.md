### getRoomState()

Get the current state of room.

***

### Returns

Object containing room state.

***

### Example
```javascript
bot.getRoomState();
/*
{
      "booth": {
        "currentDJ": xxxxxxxxxxxx,
        "isLocked": false,
        "shouldCycle": true,
        "waitingDJs": []
      },
      "fx": [],
      "grabs": {},
      "meta": {
        "description": "xxxxxxxxxxxx",
        "favorite": true,
        "hostID": xxxxxxxxx,
        "hostName": "xxxxxxxx",
        "id": xxxxxxxxxxxxx,
        "minChatLevel": 1,
        "name": "xxxxxxxxxxxxxx",
        "population": 2,
        "slug": "xxxxxxxxxxxx",
        "welcome": "xxxxxxx"
      },
      "mutes": {},
      "playback": {
        "historyID": "xxxxxxx-xxx-xx-xxxxx-xxxxxxxxxxx",
        "media": {
          "author": "xxxxxxxxxxxxx",
          "cid": "xxxxxxxxx_xxx",
          "duration": 144,
          "format": 1,
          "id": xxxxxxxxxxx,
          "image": "http://i.ytimg.com/vi/xxxxxxx_xxx/default.jpg",
          "title": "xxxxxxxxxx"
        },
        "playlistID": xxxxxx,
        "startTime": "2015-06-03 16:18:47.177233"
      },
      "role": 5,
      "users": [
        {
          "avatarID": "classic08",
          "badge": "style02",
          "gRole": null,
          "id": xxxxxxxx,
          "joined": "2014-03-14 21:56:55.248000",
          "level": 9,
          "role": 4,
          "sub": 0,
          "username": "xxxxxxxxx"
        }
      ],
      "votes": {
        "xxxxxxx": 1
      }
}
*/
```