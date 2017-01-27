| Key         | Type    | Description       |
| ----------- | ------- | ----------------- |
| u           | Integer | Userid of user    |
| n           | String  | Updated room name |
| user        | Object  | User object       |
| name        | String  | Updated room name |

### Output
```javascript
{
    raw: {
        u: xxxxxxx,
        n: 'xxxxxxxxx'
    },
    user: 
      User {
        id: xxxxxx,
        username: 'plug.dj',
        ...
    },
    name: 'xxxxxxxxx'
}
```