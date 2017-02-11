#### setJar(jar)
*(5.0.0)*

Sets the [tough-cookie](https://www.npmjs.com/package/tough-cookie) jar to a custom instance that user specifies

***

### Parameters
##### jar
*<small>tough-cookie</small>*

The jar to store cookies in.

***

### Example
```javascript
const tough = require('tough-cookie');
const jar = new tough.CookieJar(undefined, {
    looseMode: true
 });

bot.setJar(jar);
```