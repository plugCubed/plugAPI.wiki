| Key     | Type  | Description                        |
| ------- | ----- | ---------------------------------- |
| vote    | Int   | User vote (1 for Woot, -1 for Meh) |
| id      | String| User ID of user                    |

### JSON
```javascript
{
    data : {
               id: 'xxxxxxxxxxxxxxxxxxxxxxxx',
               vote: 1
           }
}
```
### Example
```javascript 
bot.on('vote',function(data){
                                 var pId   = data.id;   // data.id   return user id of user
                                 var pVote = data.vote; // data.vote return vote (1 or -1) for user vote
});
```