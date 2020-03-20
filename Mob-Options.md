# Mob Options
Collection of options that can be applied to mythic mobs in their `.yml`. These are sorted by mob type in no specific order.

Example of Options being applied to mob:
```YAML
StrongZombie:
   Type: 'ZOMBIE'
   DisplayName: 'SuperStrongZombie'
   Options:
     Persistent: true
     MovementSpeed: 10.0
     Glowing: true
```
### All Mobs:
**Despawn** [true/false]: Determines if mob despawns with no players nearby. Defaulted to true.

**Persistent** [true/false]: Determines if mob stays active through /killall

**AttackSpeed** [double]: Determines mobs attack speed. Defaults to vanilla values. 

**MovementSpeed** [double]: Determines mobs movement speed. Defaults to vanilla values.

**KnockbackResistance** [double]: Determines mobs knockback resistance attribute. Defaults to vanilla values.

**FollowRange** [double]: Determines mobs AI follow range attribute. Defaults to vanilla values.
