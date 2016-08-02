This event does not send structured data, just a bare value corresponding to the user id of the user that grabbed the playing song.

### Example
```javascript 
bot.on('grab',function(id){
    // user "id" grabbed this song
});
```