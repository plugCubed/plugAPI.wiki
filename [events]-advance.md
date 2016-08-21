| Key            | Type             | Description                                         |
| -------------- | ---------------- | --------------------------------------------------- |
| currentDJ      | user object      | Current DJ                                          |
| lastPlay       | object           | Information about last play                         |
| media          | object           | Media information                                   |
| mediaStartTime | string           | Server timestamp for when the media started playing |
| earn           | boolean          | If the previous DJ earned points from his play      |

### Example
```javascript
{
    currentDJ: {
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