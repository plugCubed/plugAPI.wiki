### moderateUnBanUser(userID[, callback])
*(1.0.0 ; deprecated since 2.1.0)*

*This function will be removed in a upcoming version.*
Use [moderateUnbanUser](#moderateunbanuseruserid-callback-1) instead.

***
***

### moderateUnbanUser(userID[, callback])
*(2.1.0)*

Unbans an user from the room.
The bot needs to have manager permission or higher.

***

### Parameters

##### userID *<small>string</small>*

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