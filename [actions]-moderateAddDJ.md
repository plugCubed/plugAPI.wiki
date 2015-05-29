### moderateAddDJ(userID[, callback])

Add a DJ to Waitlist/Booth.
The bot needs to have bouncer permission or higher.

***

### Parameters

##### userID *<small>string</small>*

The user's ID.

##### callback *<small>function (optional)</small>*

Callback function to be called with data from server.

***

### Returns

`true` if request queued; otherwise `false`

***

### Example
```javascript
// Add user 'xxxxxxxxx' to Booth/Waitlist
bot.moderateAddDJ('xxxxxxxxx');
```