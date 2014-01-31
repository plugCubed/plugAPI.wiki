|Key|Type|Description|
|---|----|-----------|
|moderator|String| Username of mod|
|clear    |Boolean| Booth Cleared (True or False) |
|locked   |Boolean| Booth Locked (True or False)  |


Example
```
{ data: { moderator: 'xxxxxxxxxxx', clear: false, locked: false },
  type: 'boothLocked' }
```