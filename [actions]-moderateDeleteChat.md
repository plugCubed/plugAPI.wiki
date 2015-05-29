### moderateDeleteChat(cID[, callback])

Delete a chat message.
The bot needs to have bouncer permission or higher.

***

### Parameters

##### cID *<small>string</small>*

The chat message ID.

##### callback *<small>function (optional)</small>*

Callback function to be called with data from server.

***

### Returns

`true` if request queued; otherwise `false`

***

### Example
```javascript
// Delete message with cID 'xxxxxxxxxxx'
bot.moderateDeleteChat('xxxxxxxxx');
```