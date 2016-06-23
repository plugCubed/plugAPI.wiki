| Key               | Type   | Description                                                   |
| ----------------- | ------ | ------------------------------------------------------------- |
| username          | String | Username of user                                              |
| sub               | Int    | (0 - no subscriber, 1 - subscriber)                           |
| language          | String | Language of user                                              |
| level             | Int    | User level                                                    |
| avatarID          | String | Avatar of user                                                |
| joined            | Time   | Time when user joined plug.dj                                 |
| id                | String | User ID of user                                               |
| badge             | String | Badge of user                                                 |
| role              | Int    | User role in the room                                         |
| grole             | Int    | User global role (BA, Admin)                                  |
| slug              | String | Users slug                                                    |
| silver            | Bool   | User is silver subscriber                                     |
| guest             | Bool   | User is guest                                                 |

### Example
```javascript
{
    avatarID: 'base10',
    badge: null,
    blurb: undefined,
    gRole: 0,
    grab: false,
    id: xxxxxxxx,
    ignores: undefined,
    joined: '2016-06-13 09:25:56.758020',
    language: null,
    level: 4,
    notifications: undefined,
    pp: undefined,
    pw: undefined,
    role: 3,
    slug: null,
    status: 1,
    sub: 0,
    username: 'username',
    vote: 0,
    xp: undefined
}
```