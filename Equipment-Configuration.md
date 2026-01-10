The `equipment` section allows you to give mobs custom gear, such as weapons, armor, or tools, including name, lore, enchantments, attributes, and durability.

### Example
```Json
"equipment": {
  "mainhand": {
    "material": "DIAMOND_SWORD",
    "damage": 10,
    "name": "<gold>Epic Sword",
    "lore": [
      "A powerful weapon",
      "with custom lore!"
    ],
    "enchants": {
      "sharpness": 5,
      "fire_aspect": 2
    },
    "attributes": {
      "ATTACK_SPEED": 1.6,
      "ATTACK_DAMAGE": 10.0
    }
  },
  "helmet": {
    "material": "DIAMOND_HELMET",
    "name": "<blue>Helm of Protection",
    "enchants": {
      "protection": 4
    }
  }
}
```

### Options
* Slots - all options apply to these slots.
  * `mainhand`, `offhand`, `helmet`, `chestplate`, `leggings`, `boots`
* `material` - Minecraft material (weapon/armor/tool)
* `damage` - (Optional) Percentage of durability to remove (0–100)
* `name` - (Optional) Custom display name(supports MiniMessage).
* `lore` - (Optional) List of lore text(supports MiniMessage).
* `enchants` - (Optional) List of enchantments and their levels.
* `attributes` - (Optional) List of Attribute modifiers for the item.

Notes
* MiniMessage Support
  * name and lore support MiniMessage formatting for colors and text effects.
  * Example: <gold>Epic Sword will show in gold.

### Example
```Json
"SKELETON": [
  {
    "replacement": "WITHER_SKELETON",
    "equipment": {
      "mainhand": {
        "material": "STONE_SWORD",
        "enchants": {
          "FIRE_ASPECT": 1
        },
        "name": "<red>Wither Sword"
      },
      "helmet": {
        "material": "IRON_HELMET",
        "attributes": {
          "MAX_HEALTH": 5
        }
      }
    }
  }
]
```
This Wither Skeleton will spawn with a custom stone sword (Sharpness 3, red name) and an iron helmet that increases max health by 5.