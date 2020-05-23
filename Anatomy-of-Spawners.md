# Spawner
These are custom spawners that support Mythic Mobs. Stored in `/plugins/SwordCraftOnline/Spawners/` in `.yml`. Currently containing full control over mob type, mob level, spawning radius, etc. 

## Creation of a spawner.yml:
In this example we will use the 'SkeletonKing.yml'. This is a baseline spawner file that will spawn the Skeleton King mob. The file name does not have to match what spawner you intend to create for multiple spawners can be stored in one .yml. I.e. `FloorOne.yml` can store all spawners related to Floor One of Aincrad. Inside the file, the first indentation marks a single spawner instance. 

A spawner needs 1 valid mythic mob name to be considered a valid spawner:
```YAML
SkeletonKingFast:
   MythicMob: 'SkeletonKing'
```
Shown above is a base line spawner with no conditional modifiers.

## Spawner Options:
Collection of options that can be applied to spawners in their `.yml`. 

Example of options being applied to a spawner:
```YAML
SkeletonKingFast:
   MythicMob: 'SkeletonKing'
   Size: 8
   SizeUpperBound: 2
```
**Size** [Integer]: Determines the number of mobs spawned when activated. Defaulted to 5.

**SizeUpperBound** [Integer]: Adds an upper bound offset to the number of mobs spawned when activated. Calculation: `# of mobs spawned from lower bound + random(upper bound)`. Might be removed in future update. Defaulted to 0.

**SizeLowerBound** [Integer]: Similar to upper bound. Adds a lower offset to the number of mobs spawned. Calculation: `Size - random(lower bound) = # of mobs spawned`. Defaulted to 2.

**MobLevel** [Integer]: Determines the mythic mob level when spawned. Each mob spawned has own calculation done when determining mob level. Defaulted to 1.

**MobLevelUpperBound** [Integer]: Adds an upper bound offset to the level of the mobs spawned. Calculation: `Level of mobs from lower bound + random(upper bound)`. Might be removed in future update. Defaulted to 0.

**MobLevelLowerBound** [Integer]: Similar to upper bound. Adds a lower offset to the level of mobs spawned. Calculation: `Mob Level - random(lower bound) = Level of mob`. Defaulted to 0.

**Radius** [Integer]: Determines the radius of the spawners location in which mobs are spawned. Defaulted to 5.

**Range** [Integer]: Determines the range in which the player must be within to activate spawner. Value is distance from spawner to player. Defaulted to 5.

**Cooldown** [Integer]: Determines the cooldown of a spawner in seconds. Defaulted to 7.

**NearbyBounds** [Integer]: Determines how many mobs of similar type can be nearby. I.e. greater than 4 deactivates spawner. Defaulted to 4.

**AllowNightwave** [true/false]: Determines if spawner can be converted to nightwave difficulty during event. Effects mob spawn rate, mob level, etc. Defaulted to true.