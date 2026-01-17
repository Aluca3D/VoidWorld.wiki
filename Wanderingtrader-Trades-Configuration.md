This file defines custom trades for the Wandering Trader.
Each trade specifies its cost items, result item, and usage limits.
A random subset of trades is selected each time the trader spawns.

### Structure


```json
{
  "min": 2,
  "max": 5,
  "tradeList": [
    {
      "maxUses": 8,
      "costItems": [
        {
          "amount": 1,
          "material": "emerald"
        }
      ],
      "resultItem": {
        "amount": 1,
        "material": "glow_berries"
      }
    }
  ]
}
```

### Options
* `min` / `max` - Minimum/Maximum number of trades the trader will receive
* `tradeList` - Pool of all possible trades
  * `maxUses` - Maximum times the trade can be used
  * `uses` - (Optional) Starting number of uses (default: 0)
  * `costItems` - List of required payment items (max 2 supported)
  * `resultItem` - Item the trader gives

Items can me customized exactly as in the [Mob Loot Configuration](Mob-Loot-Configuration),
This includes names, lore, enchantments, attributes, and damage values.

### Example
```json
{
  "min": 2,
  "max": 5,
  "tradeList": [
    {
      "maxUses": 8,
      "costItems": [
        {
          "amount": 1,
          "material": "emerald"
        }
      ],
      "resultItem": {
        "amount": 2,
        "material": "glow_lichen"
      }
    },
    {
      "maxUses": 2,
      "costItems": [
        {
          "amount": 5,
          "material": "emerald"
        },
        {
          "amount": 8,
          "material": "bamboo"
        }
      ],
      "resultItem": {
        "amount": 1,
        "material": "panda_spawn_egg"
      }
    }
  ]
}
```
What this does
* Trader receives 2–5 random trades
  * Trade 1
    * 1 Emerald → 2 Glow Lichen, Max uses: 8
  * Trade 2
    * 5 Emerald + 8 Bamboo → Panda Spawn Egg, Max uses: 2