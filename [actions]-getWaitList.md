### getWaitList()

Get a list of all users in waitlist in the room.

***

### Returns

List of user object of all users in waitlist in the room.

***

### Example
```javascript
bot.getWaitList();
/*
[
    {
        username: 'username',
        status: 0,
        fans: 3,
        listenerPoints: 164,
        language: 'en',
        avatarID: 'bud03',
        id: 'xxxxxxxxxxxxxxxxxxxxxxxx',
        curatorPoints: 0,
        djPoints: 76
    }, {
        username: 'username',
        status: 0,
        fans: 2,
        listenerPoints: 46,
        language: 'en',
        avatarID: 'bud01',
        id: 'xxxxxxxxxxxxxxxxxxxxxxxx',
        curatorPoints: 40,
        djPoints: 1
    }
]
*/
```