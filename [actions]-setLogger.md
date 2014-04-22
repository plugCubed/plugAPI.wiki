### setLogObject(logObject)
*(1.0.0 ; deprecated since 2.1.0)*

*This function will be removed in a upcoming version.*
Use [setLogger](#setloggerlogobject-1) instead.

***
***

### setLogger(logObject)
*(2.1.0)*

Set an object to be the new logger.
Requires a function under the name `log`.

***

### Parameters

##### logObject *<small>object</small>*

Logger object

***

### Returns

`true` if logger set; otherwise `false`

***

### Example
```javascript
// Change the logger to only write messages to console and not include the timestamp.
bot.setLogger({
    log: function() {
        var args = Array.prototype.slice.call(arguments);
        console.log.apply(console, args);
    }
});
```