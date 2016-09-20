### havePermission(userID, permission, global)

Check if a user's permission matches the permission

***

### Parameters

##### userID *<small>number</small>*

ID of the user.

##### permission *<small>number</small>*

The permission to check (one of the following):

```javascript
PlugAPI.ROOM_ROLE.NONE
PlugAPI.ROOM_ROLE.RESIDENTDJ
PlugAPI.ROOM_ROLE.BOUNCER
PlugAPI.ROOM_ROLE.MANAGER
PlugAPI.ROOM_ROLE.COHOST
PlugAPI.ROOM_ROLE.HOST
```

##### global *<small>boolean (optional)</small>*

Whether to only check for global permission (BA / Admin) or to check both (Default is false)

***

### Returns

`true` if user's permission matches; otherwise it returns `false`

***

**Note:** If utilizing plugAPI's command handler it would be `data.havePermission` and checks for both normal roles and global roles and also includes an optional callback function.

***
### Example
```javascript
// Check for Bouncer & above permissions
if (bot.havePermission(1234567, PlugAPI.ROOM_ROLE.BOUNCER)) {
    // code here
}

// Check for BA / Admin only
if (bot.havePermission(1234567, PlugAPI.ROOM_ROLE.BOUNCER, true)) {
    // code here
}
```

