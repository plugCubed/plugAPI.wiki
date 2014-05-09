### getUser(userID)

Get a user.

***

### Parameters

##### userID *<small>string</small>*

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
    username: 'username',
    status: 0,
    fans: 3,
    listenerPoints: 164,
    language: 'en',
    avatarID: 'bud03',
    id: 'xxxxxxxxxxxxxxxxxxxxxxxx',
    curatorPoints: 0,
    djPoints: 76
}
*/
```