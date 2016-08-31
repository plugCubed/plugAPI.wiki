### getUser(userID)

Get a user.

***

### Parameters

##### userID *<small>number</small>*

ID of the user.

***

### Returns

User object of the user or `null` if not currently in the room.

***

### Example
```javascript
bot.getUser('xxxxxxxxxxxxxxxxxxxxxxxx');
/*
{
    avatarID: 'rave01',
    badge: 'raveset-g',
    blurb: undefined,
    gRole: 0,
    grab: false,
    id: 5125521,
    ignores: undefined,
    joined: 'xxxx-xx-xx xx:xx:xx.xxxxx',
    language: null,
    level: 12,
    notifications: undefined,
    pp: undefined,
    pw: undefined,
    role: 1,
    slug: null,
    status: 1,
    sub: 0,
    username: 'xxxxxxxxxx',
    vote: 0,
    xp: undefined
}

*/
```