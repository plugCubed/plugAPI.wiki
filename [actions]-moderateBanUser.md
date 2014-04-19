### moderateBanUser(userID[, reason[, duration[, callback]]])

Bans an user from the room.
The bot needs to have bouncer permission or higher.

***

### Parameters

##### userID
*<small>string</small>*

The user's ID.

##### reason (optional)
*<small>int</small>*

Reason for ban.
* 0: Spamming or trolling **(default)**
* 1: Verbal abuse or offensive language
* 2: Playing offensive videos/songs
* 3: Repeatedly playing inappropriate genre(s)
* 4: Negative attitude

##### duration (optional)
*<small>int</small>*

Duration of ban.
* 60: Hour
* 1440: Day
* -1: Forever **(default)**

##### callback (optional)
*<small>function</small>*

Callback function.

***

### Example
```javascript
// Ban user forever for spamming or trolling
bot.moderateBanUser('xxxxxxxxxxxxxxxxxxxxxxxx');
// Ban user for a day for negative attitude
bot.moderateBanUser('xxxxxxxxxxxxxxxxxxxxxxxx', 4, 1440);
```