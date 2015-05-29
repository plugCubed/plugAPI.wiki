#### grab([callback])

Grabs the actual song.

Trying to grab the current song to the active playlist. If no playlist is currently activated the function returns false.

***

### Parameters

##### callback *<small>function (optional)</small>*

Callback function to be called with data from server.

***

### Returns

`Boolean` If the REST request got queued or not

***

### Example
```javascript
//without callback
bot.grab();

//with callback
bot.grab(function() {
    bot.sendchat('Grab!');
});
```