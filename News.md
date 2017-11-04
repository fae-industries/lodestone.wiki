## Latest News

```
GET http://lodestone.raelys.com/news/:category
```

### Description
Returns the latest news for the given category. Available categories include:

* Topics
* Notices
* Maintenance
* Updates
* Status

### Examples

```
GET http://lodestone.raelys.com/news/topics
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
GET http://lodestone.raelys.com/news/updates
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

## Subscribe

```
GET http://lodestone.raelys.com/news/subscribe
```

### Query Parameters

| Parameter | Description |
| --------- | ----------- |
| url | Discord webhook URL |
| topics | **1** to subscribe, **0** to unsubscribe |
| notices | **1** to subscribe, **0** to unsubscribe |
| maintenance | **1** to subscribe, **0** to unsubscribe |
| updates | **1** to subscribe, **0** to unsubscribe |
| status | **1** to subscribe, **0** to unsubscribe |

### Examples

```
GET http://lodestone.raelys.com/news/subscribe?url=https://discordapp.com/api/webhooks/ID/TOKEN&topics=1&notices=1&maintenance=1&updates=1&status=1
```

```json
{
    "topics": true,
    "notices": true,
    "maintenance": true,
    "updates": true,
    "status": true
}
```