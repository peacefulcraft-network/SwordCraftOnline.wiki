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
## All Mobs:
**Despawn** [true/false]: Determines if mob despawns with no players nearby. Defaulted to true.

**Persistent** [true/false]: Determines if mob stays active through /killall

**AttackSpeed** [double]: Determines mobs attack speed. Defaults to vanilla values. 

**MovementSpeed** [double]: Determines mobs movement speed. Defaults to vanilla values.

**KnockbackResistance** [double]: Determines mobs knockback resistance attribute. Defaults to vanilla values.

**FollowRange** [double]: Determines mobs AI follow range attribute. Defaults to vanilla values.

**Glowing** [true/false]: Makes mobs glow. Default to false

**Collidable** [true/false]: Determines if mob has collisions. These are calculated two way in vanilla minecraft. So, two instances of Mythic Mobs must be set to false to have effect. Default true.

**NoGravity** [true/false]: Determines if mob noGravity tag. Defaults false.

**Interactable** [true/false]: Determines if mob is interactable. In instance of villagers, prevents trading. Default true.

**Silent** [true/false]: Determines if mob is silent. Default false.

**NoAI** [true/false]: Determines if mob is dummy. Default false.

**NoDamageTicks** [Integer]: Determines how many ticks after damage the entity is immune to damage. Default is vanilla value.

**AlwaysShowName** [true/false]: Determines if custom name is always visible. Default false.

**PreventRandomEquipment** [true/false]: Determines if mob spawns with random equipment on. Default false.

**PreventLeashing** [true/false]: Determines if mob can be leashed or not. Default true.

**PreventRenaming** [true/false]: Determines if mob can be renamed or not. Default true.

**PreventItemPickup** [true/false]: Determines if mob can pickup items. Default false.

**HealthBar** [true/false]: Determines if mob has displayed health bar. Default true.

**PotionEffects** [String `PotionEffect-Integer`]: Holds list of potion effects placed on mob at spawn. String is [PotionEffect value]-[Integer of level]. Can be written in format:
```YAML
Options:
  PotionEffects:
    'Strength-2'
    'Haste-3'
```

## Villager Options:
Following are options that are villager specific.

**VillagerType** [type values]: The type of villager. Default nitwit.

## Undead Options:
Following are options for undead monsters. I.e. Zombie variants, skeleton.

**PreventSunburn** [true/false]: Determines if mob burns in the sun. Default false.

## Enderman Options:
Following are options for enderman.

**PreventTeleport** [true/false]: Determines if enderman can teleport. Default false.

## Creeper Options:
Following are options that are creeper specific.

**ExplosionRadius** [Integer]: Creeper explosion radius. Default is vanilla value (3).

**Powered** [true/false]: Is creeper charged or not. Default false.

**MaxFuseTicks** [Integer]: Maximum number of ticks before creeper explodes in ignition. Default is vanilla value (30).

## Horse Options:
Following are options that are horse/mule/donkey specific.

**HorseArmor** [IRON, GOLD, DIAMOND, null]: Equips horse with armor. If left empty or unassigned horse is equipped with nothing.

**CarryChest** [true/false]: Does horse have chest. Default false.

**HorseColor** [BLACK, BROWN, CHESTNUT, CREAMY, DARK_BROWN, GRAY, WHITE]: Horses color. Default value creamy.

**HorseStyle** [BLACK_DOTS, NONE, WHITE, WHITE_DOTS, WHITEFIELD]: Horses style. Default value white.

**Saddled** [true/false]: Is horse equipped with saddle. Default false.

## Iron Golem Options:
Following are options that are iron golem specific.

**PlayerCreated** [true/false]: Marks golem as player created if true. Default false.

## Cat Options:
Following are options that are cat (NOT OCELOT)specific. 

**Cat** [ALL_BLACK, BLACK, BRITISH_SHORTHAIR, CALICO, JELLIE, PERSIAN, RAGDOLL, RED, SIAMESE, TABBY, WHITE]: Determines what style of cat it is. Default false.

## Rabbit Options:
Following are options that are rabbit specific.

**Rabbit** [BLACK, BLACK_AND_WHITE, BROWN, GOLD, SALT_AND_PEPPER, THE_KILLER_BUNNY, WHITE]: Determines what style of rabbit it is. Default false.

## Sheep Options:
Following are options that are rabbit specific.

**Sheared** [true/false]: Is sheep sheared or not. Default false.

## Snowman Options:
Following are options that are snowman specific.

**Derp** [true/false]: Determines if snowman has pumpkin on head or not. Default false.

**PreventSnowmanTrail** [true/false]: Determines if snowman leaves snowtrail when moving. Default false.

## Tropical Fish Options:
Following are options that are tropical fish specific.

**Pattern** [BETTY, BLOCKFISH, BRINELY, CLAYFISH, DASHER, FLOPPER, GLITTER, KOB, SNOOPER, SPOTTY, STRIPEY, SUNSTREAK]: Determines fish pattern. Default betty.

**BodyColor** [DyeColor values]: Determines the body color of fish. Default blue.

**PatternColor** [Dyecolor values]: Determines the pattern color of fish. Default yellow.

## Slime options:
Following are options that are slime/magmacube specific.

**SlimeSize** [Integer]: Determines the size of slime. Size increases rapidly. Default value is 8.

**PreventSlimeSlize** [true/false]: Prevents slime splitting on death. Default true.

## Tameable Options:
Following are options that are tameable mob specific.

**Tamed** [true/false]: Is mob tamed. Default false.

## Ageable Options:
Following are options that are ageable mob specific.

**Adult** [true/false]: Is mob adult. If false mob is set to baby.  Default true.

**AgeLock** [true/false]: If true mob does not age. Default false.

## Colorable Options:
Following are options that are colorable mob specific. I.e. Wolf, Sheep.

**Color** [DyeColor value]: Color of influenced aspect of mob.

## Neutral Options:
Following are options for neutral mobs. I.e. Wolf, Zombie pig.

**Angry** [true/false]: Is mob angry on spawn. Default false.
