VoidWorld allows adding custom recipes using JSON configuration files. Recipes are divided into:

* Shapeless recipes – order of ingredients doesn’t matter.
* Shaped recipes – pattern-based recipes where ingredients must match a shape.
* Furnace-style recipes – smelting, blasting, smoking, or campfire cooking.

## Shapeless Recipe
### Structure
``` json
"recipe_id": {
  "result": "ITEM_MATERIAL",
  "amount": 1,
  "ingredients": {
    "ITEM": 2,
    "&2": ["ITEM1", "ITEM2"]
  }
}
```

### Options
* `result` - Minecraft material of the crafted item.
* `amount` - Quantity of the result. Default: 1
* `ingredients` - Ingredients and their quantities.
  * `ITEM` - Amount of a single material.
  * `&N` - Use & to specify multiple material options for one ingredient slot and N for the amount that is needed (crafting matches any).
  * `_tag` - Underscore-prefixed tags reference a Minecraft item tag (e.g., _logs).

### Example
```Json
"gravel_from_gunpowder": {
  "result": "GRAVEL",
  "amount": 2,
  "ingredients": {
    "DIRT": 2,
    "GUNPOWDER": 2
  }
}
```
This crafts 2 Gravel from 2 Dirt and 2 Gunpowder.

## Shaped Recipe
Shaped recipes require ingredients to be placed in a specific pattern.
### Structure
```Json
"recipe_id": {
  "result": "ITEM_MATERIAL",
  "amount": 1,
  "pattern": [
    "AB",
    "CD"
  ],
  "ingredients": {
    "A": "MATERIAL_A",
    "B": ["OPTION1", "OPTION2"],
    "C": "_tag_name"
  }
}
```

### Options
* `result` - Minecraft material of the crafted item.
* `amount` - Quantity of the result. Default: 1
* `pattern` - List of strings representing rows in the crafting grid. Each character maps to an ingredient.
* `ingredients` - Ingredients and their quantities.
  * `CHAR` - Symbole equal to one of the characters in the pattern.
    * `Item` - Single material..
    * `List` - Multiple materials as options.
    * `_tag` - Reference to a Minecraft item tag.

### Example
```Json
"oak_sapling_from_dirt_and_bone_meal": {
  "result": "OAK_SAPLING",
  "amount": 1,
  "pattern": ["DD", "BD"],
  "ingredients": {
    "D": "DIRT",
    "B": "BONE_MEAL"
  }
}
```
This crafts 1 Oak Sapling using a 2x2 pattern of Dirt and Bone Meal.

## Furnace-Like Recipes
Furnace-style recipes define smelting/cooking outputs, experience, and cooking time. Applies to Furnace, Blast Furnace, Smoker, and Campfire.
### Structure
```Json
"recipe_id": {
  "input": "INPUT_MATERIAL",
  "result": "OUTPUT_MATERIAL",
  "xp": 0.1,
  "cookingTime": 200
}
```
### Options
* `input` - Item(s) to smelt. Can be a material, list of materials, or tag (prefix _).
* `result` - Minecraft material of the crafted item.
* `xp` - Experience given to the player on crafting. Default: 0.0
* `cookingTime` - Time in ticks to cook the item. Default: 200

### Example
```Json
"iron_nugget_from_gravel": {
  "input": "GRAVEL",
  "result": "IRON_NUGGET",
  "xp": 0.4,
  "cookingTime": 125
}
```
Smelting Gravel produces 1 Iron Nugget with 0.4 XP and takes 125 ticks to cook.
