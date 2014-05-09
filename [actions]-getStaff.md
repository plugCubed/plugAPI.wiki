### getStaff()

Get a list of staff members in the room.

***

### Returns

List of user object of the staff members in the room.

***

### Example
```javascript
bot.getStaff();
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