# Intro
First to know, we use a special tag-based system and counting system to decide recipes. You can always add items into our tags to make them useful inside the recipe. If you want to make your very custom recipe, read below.   
# Modify Tag Counting
If you want to add your own tag to our recipe system, you can use the counting tags (`caupona:tags`) recipe.
Example:
```
{
"type":"caupona:tags",
"tag":"modid:tag",
"tags":["modid:tag1","modid:tag2"]
}
```
|Param|Description|
|------|------|
|type|is tag recipe|
|tag|Specify one tag to add, if specified, ignore `tags`|
|tags|Specify some tags to add, conflict with tag. |

This would cause the system to count your tag or tags in the recipe system. You can use this to disturb other recipes without modify them. Like condition more than half and/or majority. If your added tag take majority or more than half, then that recipe would not take effect.    
This is only for tags that aren't in the recipes. If you use your tag anywhere in stew/fry recipe, this would be auto generated when game loads. So there is no need to write this recipe usually.
# Ingredient Handling
By default, the mod reads smoking recipes and generate a recipe table, and mark what can be cooked and get the best cooked item by hunger. During this process, all counting tags of items before cook and cooked into would be added to the ingredient in caupona.    
For example, raw beef have a `forge:raw_beef` tag, and cooked beef have a `forge:cooked_beef` tag, then both raw beef and cooked beef will consider have both `forge:raw_beef` and `forge:cooked_beef` tag during recipe handling. So only choose one tag to write in recipe is enough.   
This have another effect: raw materials would consider cooked during cook in pot or pan, this make cooking more realistic. But cooking raw materials also increases total cooking time, the time is computed by adding up all smoking time cost on the path from raw to cooked.   
This process is convenient but it may not always needed, to override this process, a food value recipe is present:   
For example:
```
{
  "type": "caupona:food",
  "heal": 3,
  "item": {
    "item": "minecraft:red_mushroom"
  },
  "items": [
    {
      "item": "minecraft:brown_mushroom",
      "time": 0
    },
    {
      "item": "minecraft:red_mushroom"
    }
  ],
  "sat": 0.6,
  "effects": [
    {
      "level": 2,
      "time": 400,
      "effect": "minecraft:poison",
      "chance": 1.0
    },
    {
      "level": 1,
      "time": 1200,
      "effect": "minecraft:hunger",
      "chance": 1.0
    },
    {
      "level": 0,
      "time": 400,
      "effect": "minecraft:nausea",
      "chance": 1.0
    }
  ],
}
```
|Param|Description|
|------|------|
|type|is food value recipe|
|item|Item that represent this recipe, not used currently. By default, it would use first item in below, so it is not necessary to write this.|
|items|A item-time pair to mark items, if written, the recipe system would make items inside to follow this recipe. `time` is used to specify additional cooking time when cooked.|
|heal|Hunger healing, see minecraft wiki for detail|
|sat|Saturation modifier, see minecraft wiki for detail|
|effects|list of effects to add, see minecraft wiki for detail|

This recipe can overwrite food status of other items, and add effects, healing, saturation values to them without modify the original item. And also able to build a mechanic that unedible raw food can be cooked into edible dishes.    
Moreover, if item specify inside can be smoked from other material, that material would also added into this recipe automatically. However, if item specify inside this recipe can be smoked into other material, the other material would be ignored, so you can disable auto cook of some item by adding them into this recipe.     
With the example recipe, if you cooked mushroom inside a stew pot or pan, it would give you 3 hunger healing and 0.6 saturation modifier, however, you have a 100% chance to gain poison II for 20 seconds. 

## Fluid Version
We also have a fluid version of ingredient recipe.
```
{
  "type": "caupona:fluid_food",
  "fluid": "caupona:scalded_milk",
  "heal": 0,
  "item": {
    "item": "minecraft:milk_bucket"
  },
  "effects":[
    {
      "level": 0,
      "time": 400,
      "effect": "minecraft:nausea",
      "chance": 1.0
    }
  ]
  "parts": 4,
  "sat": 1.0
}
```


# Stew Pot Related
|Param|Description|
|------|------|
|type|is fluid food recipe|
|fluid|Type of fluid|
|item|A represent item for this fluid, with diet mod, diet value of this fluid would be a copy of this item.|
|parts|How many bowl of fluid can the represent item, diet value of this fluid would also divide by this.|
|sat/heal|Same as above|
|effects|Same as above|

## Dissolve recipe
Dissolve recipe is aim to add cooking time for some ingredient, and also disable all automatic recipe handling for it but not override its food value.   
**This recipe is deprecated, use food value recipe instead.**
For example:
```
{
  "type": "caupona:dissolve",
  "item": {
    "tag": "forge:cereals/corn"
  },
  "time": 10
}
```
|Param|Description|
|------|------|
|type|is dissolve recipe|
|item|Ingredient of this recipe|
|time|Additional cooking time to add|

This would make all corns would not be automatically cooked, and also add 10 ticks to boil.   
This is useful when you don't want something to cooked automatically. Such as most mods would make cooked corn pop corn, this would not happen when cooked inside the stew. 

# Concepts for cooking and frying recipe
Cooking and Frying recipe are condition based, they just carry a lot of conditions instead of specify each condition within it. Let's introduce condition first.
## Stew Base Condition
Stew base condition limits the base of stew. 
### Base Fluid Tag
```
{
  "tag": "modid:tagname1",
}
```
Represents base fluid should have corresponding tag.
