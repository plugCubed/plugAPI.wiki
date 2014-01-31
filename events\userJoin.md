| Key               | Type | Description       |
| -------           | ---- | ----------------- |
| username          |String| Username of user  |
| status            |Int   | User status (0 - Available , 1- AFK , 2-3 Gaming, 4 Idle) |
| fans              |Int   | Number of fans    |
| listenerPoints    |Int   | Number of points earned by wooting |
| language          |String| language of user |
| avatarID          |String| Avatar of user   |
| id                |String| User ID of user  |
| curatorPoints     |Int   | Number of points earned by grabbing |
| djPoints          |Int   | number of points earned by djing    |
Example:
```
{ data: 
   { username: 'username',
     status: 0,
     fans: 3,
     listenerPoints: 164,
     language: 'en',
     avatarID: 'bud03',
     id: 'xxxxxxxxxxxxxxxxxxxxxxxx',
     curatorPoints: 0,
     djPoints: 76 },
  type: 'userJoin' }
```