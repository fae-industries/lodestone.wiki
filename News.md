## Latest News

```
GET http://na.lodestonenews.com/news/:category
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
GET http://na.lodestonenews.com/news/topics
```

```json
[
    {
        "id": "4d77bf34fdadaea661529408274d9145ad2f48eb",
        "url": "http://na.finalfantasyxiv.com/lodestone/topics/detail/4d77bf34fdadaea661529408274d9145ad2f48eb",
        "title": "Developer Diaries Episode Six: Building the Battles",
        "time": "2020-04-02T11:00:00Z",
        "image": "https://img.finalfantasyxiv.com/t/4d77bf34fdadaea661529408274d9145ad2f48eb.jpg?1585819960",
        "description": "Meet the designers behind some of the game’s most iconic fights in the final episode of the developer diary series!"
    }
]
```

```
GET http://na.lodestonenews.com/news/maintenance
```

```json
[
    {
        "id": "bf957989fc3a039390b57eb84367917b989d1313",
        "url": "http://na.finalfantasyxiv.com/lodestone/news/detail/bf957989fc3a039390b57eb84367917b989d1313",
        "title": "All Worlds Maintenance (Apr. 6)",
        "time": "2020-04-03T11:54:34Z",
        "start": "2020-04-07T05:00:00Z",
        "end": "2020-04-07T10:00:00Z"
    }
]
```

**Note:** Start and end times are only available for NA, EU, and DE maintenance.

```
GET http://na.lodestonenews.com/news/updates
```

```json
[
    {
        "id": "5713dc336dfe819de92754a0a361d6a97886084d",
        "url": "http://na.finalfantasyxiv.com/lodestone/news/detail/5713dc336dfe819de92754a0a361d6a97886084d",
        "title": "FINAL FANTASY XIV Updated (Mar. 17)",
        "time": "2020-03-17T08:05:13Z"
    }
]
```

## Current Maintenance

### Description
Provides the current or latest upcoming maintenance for each of the following categories: Companion App, Game (Worlds), Lodestone, Mog Station, and PSN.

### Example

```
GET http://na.lodestonenews.com/news/maintenance/current
```

```json
{
    "companion": {
        "id": "aafa4fa3d72fbae6a4037b48fb4f7e00673d501c",
        "url": "http://na.finalfantasyxiv.com/lodestone/news/detail/aafa4fa3d72fbae6a4037b48fb4f7e00673d501c",
        "title": "Companion App Maintenance (Apr. 6)",
        "time": "2020-04-03T11:24:26Z",
        "start": "2020-04-07T05:00:00Z",
        "end": "2020-04-07T10:00:00Z",
        "emergency": false,
        "current": false
    },
    "game": {
        "id": "bf957989fc3a039390b57eb84367917b989d1313",
        "url": "http://na.finalfantasyxiv.com/lodestone/news/detail/bf957989fc3a039390b57eb84367917b989d1313",
        "title": "All Worlds Maintenance (Apr. 6)",
        "time": "2020-04-03T11:54:34Z",
        "start": "2020-04-07T05:00:00Z",
        "end": "2020-04-07T10:00:00Z",
        "emergency": false,
        "current": false
    },
    "lodestone": {
        "id": "9bdd48914edebeeabc759c455fbff9534213d0ea",
        "url": "http://na.finalfantasyxiv.com/lodestone/news/detail/9bdd48914edebeeabc759c455fbff9534213d0ea",
        "title": "The Lodestone Maintenance (Apr. 6)",
        "time": "2020-04-03T12:31:06Z",
        "start": "2020-04-07T06:00:00Z",
        "end": "2020-04-07T10:00:00Z",
        "emergency": false,
        "current": false
    },
    "mog": null,
    "psn": null
}
```

## News Feed

```
GET http://na.lodestonenews.com/news/feed
```

### Description
Provides the latest news for each category, including the Developers' Blog. The last 20 posts will be returned in reverse chronological order.

### Example

```
GET http://na.lodestonenews.com/news/feed
```

```json
[
    {
        "id": "d969ac04b0e575d8099775da448c8d4b1d07e380",
        "url": "http://na.finalfantasyxiv.com/lodestone/news/detail/d969ac04b0e575d8099775da448c8d4b1d07e380",
        "title": "Ceremony of Eternal Bonding Reservation Restrictions",
        "time": "2020-04-04T00:55:00Z",
        "category": "notices"
    },
    {
        "id": "9bdd48914edebeeabc759c455fbff9534213d0ea",
        "url": "http://na.finalfantasyxiv.com/lodestone/news/detail/9bdd48914edebeeabc759c455fbff9534213d0ea",
        "title": "The Lodestone Maintenance (Apr. 6)",
        "time": "2020-04-03T12:31:06Z",
        "start": "2020-04-07T06:00:00Z",
        "end": "2020-04-07T10:00:00Z",
        "category": "maintenance"
    },
    {
        "id": "bf957989fc3a039390b57eb84367917b989d1313",
        "url": "http://na.finalfantasyxiv.com/lodestone/news/detail/bf957989fc3a039390b57eb84367917b989d1313",
        "title": "All Worlds Maintenance (Apr. 6)",
        "time": "2020-04-03T11:54:34Z",
        "start": "2020-04-07T05:00:00Z",
        "end": "2020-04-07T10:00:00Z",
        "category": "maintenance"
    }
]
```

## All News

```
GET http://na.lodestonenews.com/news/all
```

### Description
Provides the latest news for all categories.

### Example

```
GET http://na.lodestonenews.com/news/all
```

```json
{
    "topics": [],
    "notices": [],
    "maintenance": [],
    "updates": [],
    "status": [],
    "developers": []
}
```