### getMedia()

Get the current song.

***

### Returns

Media object of the current song or `null` if no media is playing.

***

### Example
```javascript
bot.getMedia();
/*
{
    author: 'Freefire',
    cid: 'xxxxxxxx',
    duration: 333,
    format: 'x',
    id: 'xxxxxxxxxx',
    image: 'http://i.ytimg.com/vi/kT3vXUZ4TWc/default.jpg',
    title: 'Dataloss (Darth & Vader Remix)'
}
*/
```