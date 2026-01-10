This file defines what items mobs can drop when killed. Each mob type has a list of drops, with customizable quantities, chances, and additional effects like Looting bonuses.

This file defines what items mobs drop when killed.

### Structure

```json

"MOB_TYPE": {
  "drops": [
    {
      "material": "ITEM_MATERIAL",
      "amount": { "min": 1, "max": 3 },
      "chance": 0.25,
      "looting": {
        "enabled": true,
        "extra-chance-per-level": 0.05,
        "extra-amount-per-level": 1
      },
      "useDimension": false,
      "inDimension": "OVERWORLD",
      "tags": ["optional-tag"]
    }
  ]
}
```

### Options
* material – The item material the mob drops (Minecraft material name).
* amount.min / amount.max – Minimum and maximum quantity of the item to drop.
* chance – Base chance (0–1) for the item to drop.
* looting – Looting enchantment adjustments:
  * enabled – If true, Looting affects drop chance/amount.
  * extra-chance-per-level – Extra chance per Looting level.
  * extra-amount-per-level – Extra amount per Looting level.
* useDimension – If true, inDimension is used to filter drops by dimension.
* inDimension – Optional, The dimension where the drop is active, by default OVERWORLD.
  * OVERWORLD, NETHER, THE_END
* tags – Optional list of tags that further filter drops (e.g., "nether-skeleton").
* damage – Optional, specifies item durability (for tools/weapons).

### Example
``` json
"ENDERMAN": {
  "drops": [
    {
      "material": "END_STONE",
      "amount": { "min": 1, "max": 1 },
      "chance": 0.15,
      "looting": { 
        "enabled": true, 
        "extra-chance-per-level": 0.05, 
        "extra-amount-per-level": 1 
      },
      "useDimension": true
    }
  ]
}
```

This configuration makes Endermen drop 1 End Stone with a 15% chance, affected by Looting and only in the dimension where useDimension applies.