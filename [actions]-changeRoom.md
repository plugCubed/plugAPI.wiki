#### changeRoom(roomID, [callback])

Does **NOT** establish a new connection to the Plug.dj socket. Changes the room that the bot is in to the new room ID.

***

### Parameters

##### roomID *<small>string</small>*

The name of the room to join.
This is **NOT** the URL to the room but instead the identifier for the room.

**Example**
http://plug.dj/test/ would have `test` as roomID.



##### callback *<small>function (optional)</small>*

Callback function to be called with data from server.

***

### Returns

`undefined`

***

### Example
```javascript
bot.changeRoom('coding-soundtrack');
```