| Key     | Type   | Description      |
| ------- | ------ | ---------------- |
| raw.cid | String | Message id |
| raw.message | String | Message sent |
| raw.sub | Integer | Sender's subscription level |
| raw.uid | Integer | Sender's id  |
| raw.un | String | Sender's username |

#### Exemple
```javascript
bot.on('chat', function(data){
      // 2 methods to get sender's name
      console.log("Username: "+data.raw.un);
      console.log("Username: "+data.from.username);
});
```
#### Data returned (may be incomplete/incorrect)
```javascript
raw {
    cid: 'xxxxxxxx-xxxxxxxxx',
    message: 'hello world',
    sub: 0,
    uid: xxxxxx,
    un: 'username' },
id: 'xxxxxxxx-xxxxxxxxxx',
from:
  User { 
    avatarID: 'xxxxxxxx',
    badge: 'xxxxxx',
    blurb: undefined,
    gRole: 0,
    grab: false,
    id: xxxxxxx,
    ignores: undefined,
    joined: 'xxxx-xx-xx xx:xx:xx.xxxxxx',
    language: null,
    level: xx,
    notifications: undefined,
    pp: undefined,
    pw: undefined,
    role: 0,
    slug: null,
    status: x,
    sub: x,
    username: 'username',
    vote: x,
    xp: undefined},
message: 'hello world',
mentions: [],
muted: false,
type: 'message' }
```