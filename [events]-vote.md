| Key     | Type   | Description                        |
| ------- | ------ | ---------------------------------- |
| v       | Int    | User vote (1 for Woot, -1 for Meh) |
| i       | String | User ID of user                    |

### Data Returned
```javascript
{
    data: {
        i: 'xxxxxxx',
        v: 1
    }
}
```
### Example
```javascript
bot.on('vote', function(data) {
    var id   = data.i;    // data.i returns user id of user
    var vote = data.v;    // data.v returns vote (1 or -1) for user vote
});
```