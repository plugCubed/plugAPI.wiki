### getRoomScore()

Get the votes for the current playing song.

***

### Returns

Object containing amount of woots, mehs, curates and listeners.

***

### Example
```javascript
bot.getRoomScore();
/*
{
    positive: 9, // Woots
    listeners: 15, // Amount of listeners
    grabs: 1, // Grabs
    negative: 2 // Mehs
    skipped: 2 // Songs skipped
}
*/
```