| Key       | Type    | Description                     |
| --------- | ------- | ------------------------------- |
| m         | String  | Username of mod                 |
| mi        | String  | ID of mod                       |
| f         | Boolean | DJ Cycle Enabled(True or False) |
| user      | Object  | User object                     |
| cycle     | Boolean | DJ Cycle Enabled(True or False) |

### Example
```javascript
{
    raw: {
        m: 'xxxxxxxxx',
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
        joined: '2012-12-31 23:59:59.828000',
        language: null,
        level: 17,
        notifications: undefined,
        pp: undefined,
        pw: undefined,
        role: 5,
        slug: null,
        status: 1,
        sub: 1,
        username: 'xxxxxxxxx',
        vote: 0,
        xp: undefined
    },
    cycle: true
}
```