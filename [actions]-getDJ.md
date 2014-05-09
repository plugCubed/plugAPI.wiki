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