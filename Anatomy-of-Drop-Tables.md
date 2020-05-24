# Drop Table
These are custom loot tables stored in `/plugins/SwordCraftOnline/DropTables/` in `.yml`. Currently supporting drops for custom items, swordskills, experience, and vanilla items. This is a support system for the Mythic Mob class to replace the vanilla loot system in SCO.

## Creation of a DropTable.yml:
A Drop Table name in `/DropTables/` needs to match the MythicMob internal name that it is supporting. Otherwise the Drop Table will not be registered to the mob. For example, if we were creating a drop table to support the 'SkeletonKing' we would first create a SkeletonKing.yml. 
```YAML
SkeletonKingDrops:
  Drops:
```
The first aspect we pay attention to is `Drops:`. This stores the items and experience being dropped on mob death. These are stored in string format `'[Material/SwordSkill/Experience] [Amount] [Weight] [isOnce]'`. 

The first segment of the string is what is being dropped. This can be a valid Material (i.e. DIAMOND, IRON_INGOT), a Sword Skill (i.e. CriticalStrike-2-UNCOMMON), or Experience. 

The second segment stores the amount of the item being dropped. This can be a single number `20` or a range `20-32`. If given a range the amount dropped will randomly be selected from that range. 

The third segment stores the weight. This is a double from 0.0-1.0. The closer this number is to 1.0 the more likely it is to drop.

The last segment is a boolean which determines if the drop can be dropped more than once per droptable generation. If set to false it will be possible to gain multiples of a given drop. Recommended set to true on rarer drops to maintain rarity.

Filling out our Drop Table we have:
```YAML
SkeletonKingDrops:
  Drops:
  - GOLD_NUGGET 32-64 1.0 false
  - CriticalStrike-2-UNCOMMON 1 0.5 true
  - Experience 100
```

The other aspect we pay attention to is Item amount" `MinItems:` and `MaxItems:`. These store the range of items to be dropped on mob death in an integer.

If either of these values are left blank they will be handled using the following methods:
* maxItems not set: `this.drops.size() - this.minItems`
* minItems not set: iterating over (every drop + amountModifier) and rolling chance
* neither set: iterating over every drop and rolling chance.

Adding to our Drop Table we have: 
```YAML
SkeletonKingDrops:
  Drops:
  - GOLD_NUGGET 32-64 1.0 false
  - CriticalStrike-2-UNCOMMON 1 0.5 true
  - Experience 100
  MinItems: 1
  MaxItems: 4
```

## Nightwave Event:
The section `Nightwave:` contains a list of items similarly formatted as the `Drops:` section. Except these items are only dropped during a Nightwave event on the server. If left empty then no extra items will be dropped. This list is reserved for extremely rare drops. 

In addition, an extra attribute of `NightwaveChance:` is added. This is an int which determines the odds of a Nightwave drop being injected into the lootbag. I.e. `1/NightwaveChance`. 

```YAML
SkeletonKingDrops:
  Drops:
  - GOLD_NUGGET 32-64 1.0 false
  - CriticalStrike-2-UNCOMMON 1 0.5 true
  - Experience 100
  MinItems: 1
  MaxItems: 4
  Nightwave:
  - DIAMOND 1 0.2 true
  NightwaveChance: 80
```