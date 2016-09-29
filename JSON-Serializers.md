## JSON Serializers

These are some standard serializers used in Lore Expansion noted down for reference. 

***

### LoreKey

```
{
    "id": "foo",
    "category": "bar"
}
```

***

### Content

```
{
    "title": "foobar",
    "body": "My foobar brings all the boys to the yard.",
    "audio": "",
    "autoplay": false
}
```

Both `autoplay` and `audio` are optional. `audio` is the name of a `.ogg` file in `../config/loreexpansion/lore/audio/` (A value of `foobar` would play `foobar.ogg`)

***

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
    "triggerId": RESOURCELOCATION,
    "target": { ... }
}
```

[`RESOURCELOCATION`](#resourcelocation)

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
    "id": RESOURCELOCATION,
    "amount"*: 1,
    "meta"*: 0,
    "nbt"*: ""
}
```

[`RESOURCELOCATION`](#resourcelocation)

The fields marked with a `*` are optional and have their defaults listed.

The `nbt` field uses the [Vanilla Minecraft NBT String](http://minecraft.gamepedia.com/Tutorials/Command_NBT_tags) format. It is essentially one large String of JSON.