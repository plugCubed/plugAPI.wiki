### moderateRemoveDJ(userID[, callback])

Remove a DJ from the booth/waitlist.
The bot needs to have bouncer permission or higher.

***

### Parameters

##### userID *<small>number</small>*

ID of user to remove.

##### callback *<small>function (optional)</small>*

Callback function to be called with data from server.

***

### Returns

`true` if request queued; otherwise `false`

***

### Example
```javascript
// Remove user 'xxxxxx' from the booth/waitlist
bot.moderateRemoveDJ('xxxxxx');
```