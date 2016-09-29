## JSON Serializers

These are some standard serializers used in Lore Expansion noted down for reference. 

### ResourceLocation

```
{
    "domain": "foo",
    "path": "bar"
}
```

***

### TriggerData

```
{
    "triggerId": [RESOURCELOCATION](https://github.com/TehNut/LoreExpansion/wiki/JSON-Serializers#resourcelocation),
    "target": { ... }
}
```

The `target` field changes based on the `triggerId`. See the Lore Triggers section for more information.

***

### Achievement

```
{
    "id": "foo.bar"
}
```

To find the string to use for `id`, use tab completion on the `/achievement` command. It will list the ID of all registered achievements. eg: `achievement.openInventory` for "Taking Inventory".

***

### BlockPos

```
{
    "xPos": 0,
    "yPos": 0,
    "zPos": 0
}
```

Defines a position in the world.

***

### ItemStack

```
{
    "id": [RESOURCELOCATION](#resourcelocation),
    "amount"*: 1,
    "meta"*: 0,
    "nbt"*: ""
}
```

The fields marked with a `*` are optional and have their defaults listed.

The `nbt` field uses the [Vanilla Minecraft NBT String](http://minecraft.gamepedia.com/Tutorials/Command_NBT_tags) format. It is essentially one large String of JSON.