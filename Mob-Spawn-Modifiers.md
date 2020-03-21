# Mob Spawn Modifier Anatomy
Collection of options that can be applied to mythic mob in their `.yml`. Specifically, the formation and usage of spawn modifiers.

Example of spawn modifiers being applied to a mob.
```YAML
StrongZombie:
  DisplayName: 'SuperStrongZombie'
  SpawnModifiers:
    VelocityX: '2'
    VelocityY: '1-3'
```
## Spawn Modifier Options:
All options are read in as strings. Setting modifier to '1' sets definite value. Setting modifier to '1-2' sets a range in which a value is drawn from. All values are default set to 0.

**VelocityX** [String]: Sets mobs spawn velocity in x direction.

**VelocityY** [String]: Sets mobs spawn velocity in y direction.

**VelocityZ** [String]: Sets mobs spawn velocity in z direction.