| Key         | Type    | Description      |
| ----------- | ------- | ---------------- |
| u           | Integer | Userid of user   |
| d           | String  | Room description |
| user        | Object  | User object      |
| description | String  | Room description |

### Example
```javascript
{
    raw: {
        u: xxxxxxx,
        d: 'xxxxxxxxx'
    },
    user: 
      User {
        id: xxxxxx,
        username: 'plug.dj',
        ...
    },
    description: 'xxxxxxxxx'
}
```