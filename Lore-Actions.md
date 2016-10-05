## Lore Actions

Lore Actions are things that happen when a player has obtained lore. Their format is very similar to [Lore Triggers](https://github.com/TehNut/LoreExpansion/wiki/Lore-Triggers).

In your Lore JSON, these are inserted in place of the `{ ... }` listed [here](https://github.com/TehNut/LoreExpansion/wiki/JSON-Serializers#actiondata).

***

### Command Action

This action is used to run a set of commands.

ID: `loreexpansion:command`

Format: An array of Strings.

Example:

```json
"action": {
    "actionId": {
        "domain": "loreexpansion",
        "path": "command"
    },
    "data": { 
        "commands": [ 
            "/time set night" 
        ]
    }
}
```

* You can use `%player%` wherever a command takes a username and it will be replaced with the player's username.

***

### Reward Item Action

This action is used to provide a set of items to the player.

ID: `loreexpansion:reward_item`

Format: [ItemStack Serializer](https://github.com/TehNut/LoreExpansion/wiki/JSON-Serializers#itemstack) in an array.

Example:

```json
"action": {
    "actionId": {
        "domain": "loreexpansion",
        "path": "reward_item"
    },
    "data": {
        "rewards": [
            {
                "id": {
                    "domain": "minecraft",
                    "path": "diamond"
                },
                "amount": 4
            }
        ]
    }
}
```