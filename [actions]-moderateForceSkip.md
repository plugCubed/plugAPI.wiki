### moderateForceSkip([, callback])

Skips the song.
The bot needs to have bouncer permission or higher.
If the bot is currently DJing, the selfSkip method is called.

***

### Parameters

##### callback *<small>function (optional)</small>*

Callback function.

***

### Returns

`true` if request queued; otherwise `false`

***

### Example
```javascript
bot.moderateForceSkip();
```