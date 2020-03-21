# MythicMob
These are custom mobs stored in `/plugins/SwordCraftOnline/Mobs/` in `.yml`. Currently containing full control over mob type, health, Generic_Attributes, age, etc. This system was inspired by the **Mythic Mob** plugin, but the storage and extent of the options we control has been modified to suit the needs of PCN.

## Creation of a mob.yml:
In this example we will use the `SkeletonKing.yml`. This is a baseline custom Wither Skeleton mob. The file name does not have to match the mob you are creating for multiple mobs can be stored in one .yml. I.e. `SkeletonKingCrew.yml` stores information regarding the Skeleton King mob and other support mobs. Inside the file, the first indentation marks a single mob instance. A mob needs 2 core parts to be considered a valid Mythic Mob:
1. Type: The type of entity the mob will be
2. DisplayName: The name displayed above the mob and used to store the instance.
```YAML
SkeletonKing:
   Type: WITHER_SKELETON
   DisplayName: 'SkeletonKing'
```
Shown above is the bare minimum for a mythic mob instance.

## Replacing vanilla mobs:
Inside `/plugins/SwordCraftOnline/Mobs/` the `VanillaMobs.yml` file is used to replace or remove mobs from vanilla spawning patterns. 

```YAML
ENDERMAN:
  Remove: true

ZOMBIE:
  Replace: 'SkeletonKing'
```

As seen above there are two tags. `Remove` when marked true prevents the given mob from spawning entirely. `Replace` when marked with a registered mythic mob replaces the mobs spawn event with that mob.