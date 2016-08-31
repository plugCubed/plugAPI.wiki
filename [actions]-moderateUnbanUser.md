### moderateUnbanUser(userID[, callback])
*(2.1.0)*

Unbans an user from the room.
The bot needs to have manager permission or higher.

***

### Parameters

##### userID *<small>number</small>*

The user's ID.

##### callback *<small>function (optional)</small>*

Callback function.

***

### Returns

`true` if request queued; otherwise `false`

***

### Example
```javascript
bot.moderateUnbanUser('xxxxxxxxxxxxxxxxxxxxxxxx');
```