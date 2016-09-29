## Lore Triggers

Lore Triggers are a way to trigger the obtaining of Lore for a player by meeting specific requirements.

In your Lore JSON, these are inserted in place of the `{ ... }` listed [here](https://github.com/TehNut/LoreExpansion/wiki/JSON-Serializers#triggerdata).

***

### Achievement Trigger

This trigger is fired when a Player has obtained the listed achievement.

ID: `loreexpansion:achievement`

Format: [Achievement Serializer](https://github.com/TehNut/LoreExpansion/wiki/JSON-Serializers#achievement)

Example:

```
"trigger": {
    "triggerId": {
        "domain": "loreexpansion",
        "path": "achievement"
    },
    "target": { 
        "id": "achievement.openInventory" 
    }
}
```

***

### Location Trigger

This trigger is fired when a Player has reached the listed coordinates.

ID: `loreexpansion:location`

Format: [BlockPos Serializer](https://github.com/TehNut/LoreExpansion/wiki/JSON-Serializers#blockpos)

Example:

```
"trigger": {
    "triggerId": {
        "domain": "loreexpansion",
        "path": "location"
    },
    "target": { 
        "xPos": 100,
        "yPos": 5,
        "zPos": 100
    }
}
```