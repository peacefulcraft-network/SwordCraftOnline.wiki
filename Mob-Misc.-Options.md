# Mob Misc. Options Anatomy
Collection of options that can be applied in their `.yml`. Specifically miscellaneous effects such as armor, kill messages, etc.

Example of misc. options being applied to a mob:
```YAML
StrongZombie:
  Type: 'ZOMBIE'
  DisplayName: 'SuperStrongZombie'
  Drops:
    'StrongZombie'
  KillMessages:
    'You suck'
    'That's right sucker'
  Equipment:
    'HEAD IRON_CHESTPLATE'
```
## Equipment Options:
Following parameters are read in string format `[HEAD/CHEST/LEGS/FEET/HAND/OFFHAND] [Material]`.
```YAML
Equipment:
  'HEAD APPLE'
```

## Drops Options:
Drops are read in from the mobs respective droptable in the `/DropTables/` folder. The mobs internal name should match the name of their droptable. Failure to match results in no drops equipping to the mythic mob. Can be left empty to signify mob dropping nothing.
```YAML
Drops:
  '[Internal Name]`
```

### KillMessages Options:
Kill messages are read in string format. Randomly selected when mob gets a kill.
```YAML
KillMessages:
  '[Message]'
```
### Skills Options:
Sword Skills are read in string format `[Skill Name]-[Level]-[Item Tier]` and registered to mob.
```YAML
Skills:
  'CriticalStrike-1-COMMON'
```
