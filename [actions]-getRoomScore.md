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
    curates: 1, // Curates
    negative: 2 // Mehs
}
*/
```