| Key               | Type   | Description                                                   |
| ----------------- | ------ | ------------------------------------------------------------- |
| avatarID          | String | Avatar of user                                                |
| curated           | Bool   | Did the user curate current song?                             |
| curatorPoints     | Int    | Number of points earned by grabbing                           |
| dateJoined        | Time   | Time when user joined plug.dj                                 |
| djPoints          | Int    | number of points earned by djing                              |
| fans              | Int    | Number of fans                                                |
| id                | String | User ID of user                                               |
| language          | String | language of user                                              |
| listenerPoints    | Int    | Number of points earned by wooting                            |
| permission        | Int    | User permission role                                          |
| status            | Int    | User status (0 - Available, 1 - AFK, 2 - Working, 3 - Gaming) |
| username          | String | Username of user                                              |
| vote              | Int    | Vote of user (-1 - Meh, 0 - undecided, 1 - woot)              |

### Example
```javascript
{
    avatarID: 'bud03',
    curated: false,
    curatorPoints: 0,
    dateJoined: '2012-12-29T12:34:56.776000',
    djPoints: 76,
    fans: 3,
    id: 'xxxxxxxxxxxxxxxxxxxxxxxx',
    language: 'en',
    listenerPoints: 164,
    permission: 1,
    status: 0,
    username: 'username',
    vote: 0
}
```