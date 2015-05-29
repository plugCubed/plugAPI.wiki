### moderateLockWaitList(locked, clear[, callback])

*Alias of* **moderateLockBooth**

Lock/Clear the Booth/Waitlist
The bot needs to have manager permission or higher.

***

### Parameters

##### locked *<small>boolean</small>*

Lock/Unlock the booth/waitlist.

##### clear *<small>boolean</small>*

Clear the booth/waitlist.

##### callback *<small>function (optional)</small>*

Callback function to be called with data from server.

***

### Returns

`true` if request queued; otherwise `false`

***

### Example
```javascript
// Only lock booth/waitlist
bot.moderateLockWaitList(true, false);

// Lock and clear booth/waitlist
bot.moderateLockWaitList(true, true);

// Unlock booth/waitlist
bot.moderateLockWaitList(false, false);
```