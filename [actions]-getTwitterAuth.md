### getTwitterAuth(creds, callback)
*(2.0.0 ; deprecated since 2.1.0)*

*This function will be removed in a upcoming version.*
Use [getTwitterAuth](#getTwitterAuthusername-password-callback) instead.

***
***

### getTwitterAuth(username, password, callback)
*(2.1.0)*

Get your `AUTH` key by logging in with your Twitter credentials.

***

### Parameters

##### username *<small>string</small>*

Twitter username or e-mail

##### password *<small>string</small>*

Twitter password

##### callback *<small>function</small>*

Callback function.

***

### Returns

`undefined`

***

### Example
```javascript
// Login via Twitter and get auth key
var myAuth;
bot.getTwitterAuth('myTwitterUsername', 'myTwitterPassword', function(err, auth) {
    // If an error occured
    if (err) {
        console.error(err);
        return;
    }
    // If no errors occured, put auth in variable
    myAuth = auth;
});
```