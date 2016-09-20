### changeDJCycle(enabled[, callback])

Change the DJ cycle of the community.
The bot needs to have manager permission or higher.

***

### Parameters

##### enabled *<small>boolean</small>*

Enable/Disable DJ Cycle.

##### callback *<small>function (optional)</small>*

Callback function to be called with data from server.

***

### Returns

`true` if request queued; otherwise `false`

***

### Example
```javascript
// Enable DJ cycle
bot.changeDJCycle(true);
// Disable DJ Cycle with callback return
bot.changeDJCycle(false, new function(){
    bot.sendChat("DJ cycle disabled");
});
```