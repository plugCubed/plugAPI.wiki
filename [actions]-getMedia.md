### getMedia()

Get the current song.

***

### Returns

Media object of the current song or `null` if not currently in the room.

***

### Example
```javascript
bot.getMedia();
/*
{
    title: 'Freefire - Dataloss (Darth & Vader Remix)',
    format: 'x',
    author: 'Mateus Rossetto',
    cid: 'xxxxxxxx',
    duration: 332.935,
    id: 'x:xxxxxxxx'
}
*/
```