| Key       | Type    | Description                      |
| --------- | ------- | -------------------------------- |
| m         | String  | Username of mod                  |
| c         | Boolean | Booth Cleared (True or False)    |
| mi        | Int     | ID of mod                        |
| f         | Boolean | Booth Locked (True or False)     |
| user      | Object  | User object                      |
| clear     | Boolean | Booth Cleared (True or False)    |
| locked    | Boolean | Booth Locked (True or False)     |

### Example
```javascript
{
    raw: {
        m: 'xxxxxxxxx',
        c: false,
        mi: xxxxxxx,
        f: true
    },
    user: 
      User {
        avatarID: 'diner-e02',
        badge: 'plot-g',
        blurb: undefined,
        gRole: 0,
        grab: false,
        id: xxxxxxx,
        ignores: undefined,
        joined: '2012-12-31 23:59:59.999999',
        language: null,
        level: 17,
        notifications: undefined,
        pp: undefined,
        pw: undefined,
        role: 4,
        slug: null,
        status: 1,
        sub: 1,
        username: 'xxxxxxxxx',
        vote: 0,
        xp: undefined
    },
    clear: false,
    locked: true
}
```