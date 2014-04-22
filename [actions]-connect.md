#### connect(roomID)

Connect to plug.dj and join specified room

***

### Parameters

##### roomID *<small>string</small>*

The name of the room to join.
This is **NOT** the URL to the room but instead the identifier for the room.

**Example**
http://plug.dj/test/ would have `test` as roomID.

***

### Returns

`undefined`

***

### Example
```javascript
bot.connect('coding-soundtrack');
```