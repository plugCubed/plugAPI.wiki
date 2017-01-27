| Key     | Type    | Description    |
| ------- | ------- | -------------- |
| u       | Integer | Userid of user |
| w       | String  | Room welcome   |
| user    | Object  | User object    |
| welcome | String  | Room welcome   |

### Example
```javascript
{
    raw: {
        u: xxxxxxx,
        w: 'xxxxxxxxx'
    },
    user: 
      User {
        id: xxxxxx,
        username: 'plug.dj',
        ...
    },
    welcome: 'xxxxxxxxx'
}
```