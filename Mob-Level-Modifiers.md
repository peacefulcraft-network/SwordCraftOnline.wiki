# Mob Level Modifier Anatomy
Collection of options than can be applied to mythic mobs in their `.yml`. Specifically, the application of level modifiers. Level is determined on ActiveMob spawn in: `am.spawn(Location loc, int Level)`.

Level modifiers influence the rate at which the mobs generic attributes increase at a given level. In given formula: `attr += [levelmodifier] * (level - 1)`.

Example of Level Modifiers being applied to mob:
```YAML
StrongZombie:
  Type: 'ZOMBIE'
  DisplayName: 'SuperStrongZombie'
  LevelModifiers:
    Damage: 2
    Health: 3
```

## Modifiers:
If any modifier is left blank the attribute will not change with level.

**Damage** [Integer]: Changes mobs attack damage attribute.

**Health** [Integer]: Changes mobs max health attribute.

**KnockbackResistance** [Integer]: Changes mobs knockback resistance attribute.

**Power** [Integer]: Changes mobs power attribute.

**Armor** [Integer]: Changes mobs armor attribute.

**MovementSpeed** [Integer]: Changes mobs movement speed attribute

**AttackSpeed** [Integer]: Changes mobs attack speed attribute.