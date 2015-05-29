### moderateMoveDJ(userID, index[, callback])

Move a DJ in the waitlist.
The bot needs to have manager permission or higher.

***

### Parameters

##### userID *<small>string</small>*

ID of user to move.

##### index *<small>number</small>*

Index in the waitlist between 1 and 50

##### callback *<small>function (optional)</small>*

Callback function to be called with data from server.

***

### Returns

`true` if request queued; otherwise `false`

***

### Example
```javascript
// Move user 'xxxxxx' to position nb in the waitlist
bot.moderateMoveDJ('xxxxxx', nb);
```