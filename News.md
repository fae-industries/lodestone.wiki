## Latest News

```
GET http://localhost:9292/news/:category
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
GET http://localhost:9292/news/topics
```

```json
[
    {
        "id": "ebdecd69602bbfb3777756c786286dd261dd1196",
        "url": "http://na.finalfantasyxiv.com//lodestone/topics/detail/ebdecd69602bbfb3777756c786286dd261dd1196",
        "title": "FFXIV and Yoshi-P Coming to London for a Pop-Up Experience!",
        "time": "2017-10-19 06:00:00 -0400",
        "image": "https://img.finalfantasyxiv.com/t/ebdecd69602bbfb3777756c786286dd261dd1196.png?1508460709",
        "description": "We are pleased to announce that a limited-time Pop-up Experience will be opening in London, UK, celebrating the 30th Anniversary of the FINAL FANTASY series! "
    }
]
```

```
GET http://localhost:9292/news/updates
```

```json
[
    {
        "id": "1ea97d0fcc41768a13cdeef21bffa96a1042b1d5",
        "url": "http://na.finalfantasyxiv.com/lodestone/news/detail/1ea97d0fcc41768a13cdeef21bffa96a1042b1d5",
        "title": "FINAL FANTASY XIV Updated (Oct. 12)",
        "time": "2017-10-12 03:25:00 -0400"
    }
]
```

## Subscribe

```
GET http://localhost:9292/news/subscribe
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
GET http://localhost:9292/news/subscribe?url=https://discordapp.com/api/webhooks/ID/TOKEN&topics=1&notices=1&maintenance=1&updates=1&status=1
```

```json
{
    "subscriptions": {
        "topics": true,
        "notices": true,
        "maintenance": true,
        "updates": true,
        "status": true
    }
}
```