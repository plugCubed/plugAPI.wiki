| Key     | Type  | Description                        |
| ------- | ----- | ---------------------------------- |
| v       | Int   | User vote (1 for Woot, -1 for Meh) |
| i       | String| User ID of user                    |

### JSON
```javascript
{
    data : {
               i: 'xxxxxxxxxxxxxxxxxxxxxxxx',
               v: 1
           }
}
```
### Example
```javascript 
bot.on('vote',function(data){
                                 var pId   = data.i;   // data.id   return user id of user
                                 var pVote = data.v; // data.vote return vote (1 or -1) for user vote
});
```