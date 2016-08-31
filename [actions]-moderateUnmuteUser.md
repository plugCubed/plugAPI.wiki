### moderateUnmuteUser(userID[, callback])

Unmute an user.
The bot needs to have manager permission or higher.

***

### Parameters

##### userID *<small>number</small>*

The user's ID.

##### callback *<small>function (optional)</small>*

Callback function to be called with data from server.

***

### Returns

`true` if request queued; otherwise `false`

***

### Example
```javascript
// No longer mute user 'xxxxxx'
bot.moderateUnmuteUser('xxxxxx');

```