### getHost()

Get the host of the room.

***

### Returns

User object of the host or `null` if not currently in the room.

***

### Example
```javascript
bot.getHost();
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