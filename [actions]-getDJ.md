### getDJ()

Get the current DJ in the room.

***

### Returns

User object of the current DJ in the room or `null` if none is currently DJing.

***

### Example
```javascript
bot.getDJ();
/*
{
    avatarID: 'base10',
    badge: 'style04',
    blurb: undefined,
    gRole: 0,
    grab: false,
    id: 14499521,
    ignores: undefined,
    joined: 'xxxx-xx-xx xx:xx:xx.xxxxx',
    language: null,
    level: 4,
    notifications: undefined,
    pp: undefined,
    pw: undefined,
    role: 3,
    slug: 'xxxxxxxx',
    status: 1,
    sub: 0,
    username: 'xxxxxxxxx',
    vote: 0,
    xp: undefined
}
*/
```