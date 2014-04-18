| Key            | Type             | Description                                         |
| -------------- | ---------------- | --------------------------------------------------- |
| currentDJ      | string           | UserID of current DJ                                |
| djs            | array of objects | List of DJs (including current DJ)                  |
| mediaStartTime | string           | Server timestamp for when the media started playing |
| media          | object           | Media informations                                  |
| playlistID     | string           | ID of playlist that is playing                      |
| earn           | boolean          | If the previus DJ earned points from his play       |
| historyID      | string           | ID of the play in history                           |

### Example
```javascript
{
    currentDJ: 'xxxxxxxxxxxxxxxxxxxxxxxx',
    djs: [
        [Object],
        [Object],
        [Object],
        [Object],
        [Object]
    ],
    mediaStartTime: '2012-11-28 21:12:28.674382',
    media: {
        title: 'Freefire - Dataloss (Darth & Vader Remix)',
        format: 'x',
        author: 'Mateus Rossetto',
        cid: 'xxxxxxxx',
        duration: 332.935,
        id: 'x:xxxxxxxx'
    },
    playlistID: 'xxxxxxxxxxxxxxxxxxxxxxxx',
    earn: true,
    historyID: 'xxxxxxxxxxxxxxxxxxxxxxxx'
}
```