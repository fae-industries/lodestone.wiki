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

### Localization
Data is available for each category in all of the locales supported by the official Lodestone:

* NA
* EU
* FR
* DE
* JP

All of the examples below use the NA locale. To use a different locale, simply replace `na` in the request URL with your preferred locale.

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
