This file defines how certain mobs can be replaced with variants under specific conditions.

### Structure
```json
"MOB_TYPE": [
  {
    "replacement": "VARIANT_MOB",
    "interval": { "min": 5, "max": 10 },
    "useDimension": true,
    "inDimension": "NETHER",
    "isBurning": false,
    "isHitByLightning": false,
    "standingOn": "BLOCK_MATERIAL",
    "setBaby": true
    "hasEffect": "EFFECT",
    "name": "<display-name>",
    "giveTags": ["optional-tag"],
    "hasTags": ["optional-tag"],
    "equipment": {
      "mainhand": { "material": "ITEM" },
      "offhand": { "material": "ITEM" },
      "helmet": { "material": "ITEM" },
      "chestplate": { "material": "ITEM" },
      "leggings": { "material": "ITEM" },
      "boots": { "material": "ITEM" }
    },
    "attributes": {
      "MAX_HEALTH": 40.0
    },
    "passenger": {
      "setBaby": true
      "passenger": { "..." }
      "equipment": {
        "mainhand": { "material": "ITEM" },
        "offhand": { "material": "ITEM" },
        "helmet": { "material": "ITEM" },
        "chestplate": { "material": "ITEM" },
        "leggings": { "material": "ITEM" },
        "boots": { "material": "ITEM" }
      },
      "attributes": {
        "MAX_HEALTH": 40.0
      },
      "name": "<display-name>",
      "giveTags": ["optional-tag"],
    }
  }
]
```
### Options
* Settings that work with interval/hasEffect or isBurning/isHitByLightning
  * `replacement` – The mob type that replaces the original mob.
  * `useDimension`/ `inDimension`(optional) – Restrict the replacement to a specific dimension, by default `OVERWORLD`.
    * `OVERWORLD`, `NETHER`, `THE_END`
  * `name` – Optional custom display name for the replacement mob (supports MiniMessage formatting).
  * `giveTags` – Optional list of tags the mob variation spawns with.
  * `hasTags` – Optional list of tags the mob has to have.
  * `equipment` – Optional item configuration for the replacement mob’s gear, more [here](Equipment-Configuration)
  * `attributes` – Optional attribute adjustments (e.g., max health, movement speed).
  * `setBaby` - Optional setting the entity (if possible) to a baby.
  * `passenger` - Optional giving the mob a passenger (used as seen in the [**Structure**](#structure) above)
* `interval` - Optional spawn interval.
  * `min`,`max`
* `isBurning` – Only replace if the original mob is on fire.
  * `standingOn` – Only replace if the mob is on the specified block.
* `isHitByLightning` – Only replace if the mob was struck by lightning.
  * `standingOn` – Only replace if the mob is on the specified block.
* `hasEffect` – Only replace if the mob has a specific potion effect (SPEED, WEAKNESS, etc.).
  * `standingOn` – Only replace if the mob is on the specified block.

### Example
```json
"SKELETON": [
  {
    "replacement": "STRAY",
    "useDimension": true,
    "interval": { "min": 6, "max": 10 }
  },
  {
    "replacement": "BLAZE",
    "hasTags": [ "nether-skeleton" ],
    "isBurning": true,
    "useDimension": true,
    "inDimension": "NETHER"
  }
]
```
This makes Skeletons spawn as Strays every 6-10 spawns in certain dimensions, or as Blazes if burning in the Nether and it has the tag "nether-skeleton".