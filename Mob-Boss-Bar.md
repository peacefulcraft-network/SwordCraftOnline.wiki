# Mob Boss Bar Anatomy
Collection of options that can be applied to mythic mob in their `.yml`. Specifically, the formation and usage of a boss bar.

Example of boss bar being applied to a mob:
```YAML
StrongZombie:
  Type: 'ZOMBIE'
  DisplayName: 'SuperStrongZombie'
  BossBar:
    Enabled: true
    Title: 'King of the Strong Zombies'
    Range: 64
    Color: 'WHITE'
    Style: 'SOLID'
```

## Boss Bar Options:
Following are the parameters that can be edited in the mobs bossbar. If a boss bar is `Enabled` in the `.yml` these are all optional and use default values.

**Title** [String]: The title of the boss bar. Default value is mobs display name.

**Range** [Integer]: The range at which the boss bar is seen. Default is 64.

**Color** [BLUE, GREEN, PINK, PURPLE, RED, WHITE, YELLOW]: The color of the boss bar. Default WHITE.

**Style** [SEGMENTED_10, SEGMENTED_12, SEGMENTED_20, SEGMENTED_6, SOLID]: The style of the boss bar. Default SOLID.

**CreateFog** [true/false]: Determines if fog is created when bar is seen. Default false.

**DarkenSky** [true/false]: Determines if sky is darkened when bar is seen. Default false.

**PlayMusic** [true/false]: Determines if music is played when bar is seen. Default false.