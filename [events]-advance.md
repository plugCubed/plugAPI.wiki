| Key            | Type             | Description                                         |
| -------------- | ---------------- | --------------------------------------------------- |
| dj             | user object      | Current DJ                                          |
| lastPlay       | object           | Informations about last play                        |
| media          | object           | Media informations                                  |
| mediaStartTime | string           | Server timestamp for when the media started playing |
| earn           | boolean          | If the previous DJ earned points from his play       |

### Example
```javascript
{
    currentDJ: 'xxxxxxxxxxxxxxxxxxxxxxxx',
    dj: {
        user: {
            id: 'xxxxxxxxxxxxxxxxxxxxxxxx',
            username: 'plug.dj',
            ...
        }
    },
    lastPlay: {
        dj: {
            user: {
                id: 'xxxxxxxxxxxxxxxxxxxxxxxx',
                username: 'plug.dj',
                ...
            }
        },
        media: {
            title: 'Freefire - Dataloss (Darth & Vader Remix)',
            format: 'x',
            author: 'Mateus Rossetto',
            cid: 'xxxxxxxx',
            duration: 332.935,
            id: 'x:xxxxxxxx'
        },
        score: {
            positive: 5,
            listeners: 9,
            curates: 1,
            negative: 0
        }
    },
    media: {
        title: 'Freefire - Dataloss (Darth & Vader Remix)',
        format: 'x',
        author: 'Mateus Rossetto',
        cid: 'xxxxxxxx',
        duration: 332.935,
        id: 'x:xxxxxxxx'
    },
    mediaStartTime: '2012-11-28 21:12:28.674382',
    earn: true
}
```