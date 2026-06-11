This is a **Minecraft Forge** mod which adds **Brick Furnaces** to the game.

![All Furnaces](https://raw.githubusercontent.com/cech12/BrickFurnace/master/material/all_furnaces.png)

## Dependencies

The Fabric / Quilt version needs the following mods:

- Fabric API ([Github](https://github.com/FabricMC/fabric), [Curseforge](https://www.curseforge.com/minecraft/mc-mods/fabric-api), [Modrinth](https://modrinth.com/mod/fabric-api)) 
- Cloth Config API ([Github](https://github.com/shedaniel/cloth-config), [Curseforge](https://www.curseforge.com/minecraft/mc-mods/cloth-config), [Modrinth](https://modrinth.com/mod/cloth-config))

## Blocks
The mod adds three furnaces:
* [Brick Furnace](Brick-Furnace)
* [Brick Blast Furnace](Brick-Blast-Furnace)
* [Brick Smoker](Brick-Smoker)

## Features
* All furnaces have a better game performance (less lags), because they use the mechanisms of [FastFurnace](https://github.com/Shadows-of-Fire/FastFurnace) mod.
* Vanilla recipes can be disabled or blacklisted for brick furnaces.
* Additional recipes only for the brick furnaces can be added with data packs.

## Config

### vanillaRecipesEnabled (since 1.5.0)
You can enable/disable the usage of the recipe types `"minecraft:smelting"`, `"minecraft:blasting"`, `"minecraft:smoking"` inside of corresponding brick furnaces with the config option `vanillaRecipesEnabled`. (**default: enabled**)

### recipeBlockedList (since 1.5.0)

_before 3.0.0.0 it was called recipeBlacklist_

This config value is a comma seperated list of recipe ids which should not be used by the brick furnaces.

Examples:
* `""` - no recipe is blocked (**default value**)
* `"baked_potato"` - only Baked Potato recipe (of Furnace) is disabled inside of brick furnaces.
* `"baked_potato,baked_potato_from_smoking,othermod:other_baked_food"` - Baked Potato recipes of Furnace and Smoker are disabled inside of brick furnaces as well as the `other_baked_food` recipe of the `othermod` mod.

Has only an effect if `vanillaRecipesEnabled` is enabled.

### cookTimeFactor
You can set a cook time factor with the config option `cookTimeFactor`.

Examples:
* 1.0 - same time as the corresponding vanilla furnaces (**default value**)
* 0.5 - half the time
* 2.0 - twice the time

This factor influences only the recipe types `"minecraft:smelting"`, `"minecraft:blasting"`, `"minecraft:smoking"` inside of the corresponding brick furnace variant.

Has only an effect if `vanillaRecipesEnabled` is enabled.

### burnTimeFactor

(since 1.21.1-4.2.1.0)

You can set a burn time factor (fuel efficiency) with the config option `burnTimeFactor`.

Examples:
* 1.0 - same time as the corresponding vanilla furnaces (**default value**)
* 0.5 - half the time [less efficient]
* 2.0 - twice the time [more efficient]

This factor influences the burn time of all burnable items that are put into the Brick Funrace variants.

### cookTimeFactor & burnTimeFactor examples

Vanilla furnaces (for comparison)
| furnace | cook time | Log burn time | number of items |
|---|---|---|---|
| Furnace | 200 | 300 | 1.5 |
| Smoker | 100 | 150 | 1.5 |
| Blast Furnace | 100 | 150 | 1.5 |

cookTimeFactor 1, burnTimeFactor 1 [default]
| furnace | cook time | Log burn time | number of items |
|---|---|---|---|
| Brick Furnace | 200 | 300 | 1.5 |
| Brick Smoker | 100 | 150 | 1.5 |
| Brick Blast Furnace | 100 | 150 | 1.5 |

cookTimeFactor 0.5, burnTimeFactor 1
| furnace | cook time | Log burn time | number of items |
|---|---|---|---|
| Brick Furnace | 100 | 150 | 1.5 |
| Brick Smoker | 50 | 75 | 1.5 |
| Brick Blast Furnace | 50 | 75 | 1.5 |

cookTimeFactor 1, burnTimeFactor 2
| furnace | cook time | Log burn time | number of items |
|---|---|---|---|
| Brick Furnace | 200 | 600 | 3 |
| Brick Smoker | 100 | 300 | 3 |
| Brick Blast Furnace | 100 | 300 | 3 |

cookTimeFactor 0.5, burnTimeFactor 2
| furnace | cook time | Log burn time | number of items |
|---|---|---|---|
| Brick Furnace | 100 | 300 | 3 |
| Brick Smoker | 50 | 15 | 3 |
| Brick Blast Furnace | 50 | 15 | 3 |

cookTimeFactor 0.75, burnTimeFactor 1.5
| furnace | cook time | Log burn time | number of items |
|---|---|---|---|
| Brick Furnace | 150 | 337.5 | 2.25 |
| Brick Smoker | 75 | 168.75 | 2.25 |
| Brick Blast Furnace | 75 | 168.75 | 2.25 |

## CraftTweaker Recipes

You can add special recipes for the brick furnaces with the CraftTweaker mod.

### since CraftTweaker for Minecraft 1.17

The following example adds a recipe to the **Brick Furnace** that "smelts" a stick to a diamond.
```
<recipetype:brickfurnace:smelting>.addJsonRecipe("test", {
  ingredient:{item:<item:minecraft:stick>.registryName},
  result:<item:minecraft:diamond>.registryName,
  experience:0.3 as float,
  cookingtime:200
});
```

The following example adds a recipe to the **Blast Brick Furnace** that "smelts" a stick to a diamond.
```
<recipetype:brickfurnace:blasting>.addJsonRecipe("test", {
  ingredient:{item:<item:minecraft:stick>.registryName},
  result:<item:minecraft:diamond>.registryName,
  experience:0.3 as float,
  cookingtime:100
});
```

The following example adds a recipe to the **Brick Smoker** that "cooks" a stick to a diamond.
```
<recipetype:brickfurnace:smoking>.addJsonRecipe("test", {
  ingredient:{item:<item:minecraft:stick>.registryName},
  result:<item:minecraft:diamond>.registryName,
  experience:0.3 as float, 
  cookingtime:100
});
```

### before CraftTweaker for Minecraft 1.16

The following example adds a recipe to the **Brick Furnace** that "smelts" a stick to a diamond.
```
<recipetype:brickfurnace:smelting>.addJSONRecipe("test", {
  ingredient:{item:<item:minecraft:stick>.registryName},
  result:<item:minecraft:diamond>.registryName,
  experience:0.3 as float,
  cookingtime:200
});
```

The following example adds a recipe to the **Blast Brick Furnace** that "smelts" a stick to a diamond.
```
<recipetype:brickfurnace:blasting>.addJSONRecipe("test", {
  ingredient:{item:<item:minecraft:stick>.registryName},
  result:<item:minecraft:diamond>.registryName,
  experience:0.3 as float,
  cookingtime:100
});
```

The following example adds a recipe to the **Brick Smoker** that "cooks" a stick to a diamond.
```
<recipetype:brickfurnace:smoking>.addJSONRecipe("test", {
  ingredient:{item:<item:minecraft:stick>.registryName},
  result:<item:minecraft:diamond>.registryName,
  experience:0.3 as float, 
  cookingtime:100
});
```

## Datapack Recipes

Since 1.5.0 it is possible to add special recipes for the 3 brick furnaces with data packs.
All recipes have the same structure as the corresponding vanilla recipe types.

The only difference is the `type` value. 

### Since 1.20.6

**Smelting Example**: (`"type": "brickfurnace:smelting"`)
```
{
  "type": "brickfurnace:smelting",
  "ingredient": {
    "item": "minecraft:iron_ore"
  },
  "result": { 
    "id": "minecraft:iron_nugget"
  },
  "experience": 0.3,
  "cookingtime": 200
}
```

**Blasting Example**: (`"type": "brickfurnace:blasting"`)
```
{
  "type": "brickfurnace:blasting",
  "ingredient": {
    "item": "minecraft:iron_ore"
  },
  "result": { 
    "id": "minecraft:iron_nugget"
  },
  "experience": 0.3,
  "cookingtime": 100
}
```

**Smoking Example**: (`"type": "brickfurnace:smoking"`)
```
{
  "type": "brickfurnace:smoking",
  "ingredient": {
    "item": "minecraft:wheat"
  },
  "result": { 
    "id": "minecraft:bread"
  },
  "experience": 0.3,
  "cookingtime": 100
}
```

### Before 1.20.6

**Smelting Example**: (`"type": "brickfurnace:smelting"`)
```
{
  "type": "brickfurnace:smelting",
  "ingredient": {
    "item": "minecraft:iron_ore"
  },
  "result": "minecraft:iron_nugget",
  "experience": 0.3,
  "cookingtime": 200
}
```

**Blasting Example**: (`"type": "brickfurnace:blasting"`)
```
{
  "type": "brickfurnace:blasting",
  "ingredient": {
    "item": "minecraft:iron_ore"
  },
  "result": "minecraft:iron_nugget",
  "experience": 0.3,
  "cookingtime": 100
}
```

**Smoking Example**: (`"type": "brickfurnace:smoking"`)
```
{
  "type": "brickfurnace:smoking",
  "ingredient": {
    "item": "minecraft:wheat"
  },
  "result": "minecraft:bread",
  "experience": 0.3,
  "cookingtime": 100
}
```
