| Key       | Type   | Description              |
| --------- | ------ | ------------------------ |
| moderator | string | Username of moderator    |
| index     | int    | New position             |
| old       | int    | Old position             |
| userID    | string | UserID of the moved user |

Example:
```
{ data:
   { moderator: 'xxxxxxxxx',
     index: 3,
     old: 5,
     userID: 'xxxxxxxxxxxxxxxxxxxxxxxx' },
  type: 'modMoveDJ' }
```