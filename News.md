## Latest News

```
GET http://na.lodestone.raelys.com/news/:category
```

### Description
Returns the latest news for the given category. Available categories include:

* Topics
* Notices
* Maintenance
* Updates
* Status
* Developers

### Examples

```
GET http://na.lodestone.raelys.com/news/topics
```

```json
[
    {
        "id": "aee832c2c57456a26f36531c78380e74202d0d75",
        "url": "http://na.finalfantasyxiv.com//lodestone/topics/detail/aee832c2c57456a26f36531c78380e74202d0d75",
        "title": "Patch 4.11 Notes",
        "time": "2017-10-24T05:00:00Z",
        "image": "https://img.finalfantasyxiv.com/t/aee832c2c57456a26f36531c78380e74202d0d75.png?1508821611",
        "description": "Patch 4.11 is now live, and brings the very first Ultimate difficulty high-end duty, The Unending Coil of Bahamut (Ultimate)!"
    }
]
```

```
GET http://na.lodestone.raelys.com/news/updates
```

```json
[
    {
        "id": "90cefb212990bede36843a62d824b62533fd843e",
        "url": "http://na.finalfantasyxiv.com/lodestone/news/detail/90cefb212990bede36843a62d824b62533fd843e",
        "title": "FINAL FANTASY XIV Updated (Oct. 27)",
        "time": "2017-10-27T09:10:38Z"
    }
]
```

## News Feed

```
GET http://na.lodestone.raelys.com/news/feed
```

### Description
Provides the latest news for each category, including the Developers' Blog. The last 20 posts will be returned in reverse chronological order.

### Examples

```
GET http://na.lodestone.raelys.com/news/feed
```

```json
[
    {
        "id": "80cd4583bf743600105b947d6906d0909189e479",
        "url": "http://na.finalfantasyxiv.com/lodestone/news/detail/80cd4583bf743600105b947d6906d0909189e479",
        "title": "Regarding Character Creation Restrictions and Statuses of Congested/Preferred Worlds",
        "time": "2018-10-17T15:00:00Z",
        "category": "notices"
    },
    {
        "id": "58e3d1620152eb5e0197b45aac0b337bcc0a580d",
        "url": "http://na.finalfantasyxiv.com/lodestone/topics/detail/58e3d1620152eb5e0197b45aac0b337bcc0a580d",
        "title": "FINAL FANTASY XIV – The Best Compilation Album Coming Soon!",
        "time": "2018-10-17T07:30:00Z",
        "image": "https://img.finalfantasyxiv.com/t/58e3d1620152eb5e0197b45aac0b337bcc0a580d.png?1539761302",
        "description": "As part of our celebration of FINAL FANTASY XIV’s fifth anniversary, we asked Warriors of Light all over the world to cast their votes in the Fan Favorite Music Poll. The top 50 songs have been compiled into a brand-new album featuring the game’s main theme, Answers. Pre-order your copy today on the Square Enix Store!.",
        "category": "topics"
    },
    {
        "id": "6eb79fe84fab56bcd08e26c3388a0d4a1649f932",
        "url": "http://na.finalfantasyxiv.com/lodestone/news/detail/6eb79fe84fab56bcd08e26c3388a0d4a1649f932",
        "title": "Recovery from \"PSN\" Technical Difficulties (Oct. 16)",
        "time": "2018-10-17T01:49:40Z",
        "category": "status"
    }
]
```

## All News

```
GET http://na.lodestone.raelys.com/news/all
```

### Description
Provides the latest news for all categories.

### Examples

```
GET http://na.lodestone.raelys.com/news/all
```

```json
{
    "topics": [ ... ],
    "notices": [ ... ],
    "maintenance": [ ... ],
    "updates": [ ... ],
    "status": [ ... ],
    "developers": [ ... ]
}
```

## Subscribe

```
POST http://na.lodestone.raelys.com/news/subscribe
```

* Requires a JSON body

### Examples

#### Request

```
POST http://na.lodestone.raelys.com/news/subscribe
```

```json
{
  "url": "https://discordapp.com/api/webhooks/ID/TOKEN",
  "topics": 1,
  "notices": 0,
  "maintenance": 1,
  "updates": 1,
  "status": 0,
  "developers": 1
}
```

#### Response

```json
{
    "topics": true,
    "notices": false,
    "maintenance": true,
    "updates": true,
    "status": false,
    "developers": true
}
```


## Subscription Status

```
GET http://na.lodestone.raelys.com/news/subscribe
```

### Query Parameters

| Parameter | Description |
| --------- | ----------- |
| url | Discord webhook URL |

### Examples

```
GET http://na.lodestone.raelys.com/news/subscribe?url=https://discordapp.com/api/webhooks/ID/TOKEN
```

```json
{
    "topics": true,
    "notices": true,
    "maintenance": true,
    "updates": true,
    "status": true,
    "developers": true
}
```
