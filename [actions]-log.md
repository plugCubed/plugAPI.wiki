#### log(msg[, ...])

Log a message using logger.
Uses console.log as default, can be changed using [setLogger]([actions] setLogger).

***

### Parameters

##### msg *<small>mixed</small>*

Message to be logged.

##### ... *<small>mixed</small>*

Additional message parts to be logged.

***

### Returns

```javascript
undefined
```

***

### Example
```javascript
/*
Logging simple message
*/

bot.log('Hello World');
// 01 Jan 00:00:00 - Hello World

/*
Logging multiple objects
*/

var room = "This-is-a-string";
bot.log('Joined room', room);
// 01 Jan 00:00:00 - Joined room This-is-a-string
```
**NOTE** This example is using default logger.