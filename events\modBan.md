|Key|Type|description|
|---|----|-----------|
|moderator|String|Username of mod|
|username |String|Username of banned user|
|duration |Int   |How long user banned (60 = 1 hour, 1440 = 24 hours, -1 = Permanent)|
|ref      |String| String used in URL when banned |
|reason   |String| Ban reason|


Example:
```
{ data:
   { moderator: 'xxxxxxxxx',
     username: 'xxxxxxxxx',
     duration: 60,
     ref: 'banned',
     reason: ' ' },
  type: 'modBan' }
```