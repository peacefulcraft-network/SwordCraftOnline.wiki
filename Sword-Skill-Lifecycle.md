**Note the following conventions for labeling classes and methods in this document. `Class` `Method()`. `Method()`s probably do have arguments, though they are omitted here.

***

- **[SwordSkillManager](https://github.com/peacefulcraft-network/SwordCraftOnline/blob/master/src/net/peacefulcraft/sco/swordskills/SwordSkillManager.java)** Handles routing events from the Bukkit event loop to the [SwordSkillCaster](https://github.com/peacefulcraft-network/SwordCraftOnline/blob/master/src/net/peacefulcraft/sco/swordskills/SwordSkillCaster.java)'s Sword Skills and their SwordSkillModules.
- **[SwordSkill](https://github.com/peacefulcraft-network/SwordCraftOnline/blob/master/src/net/peacefulcraft/sco/swordskills/SwordSkill.java)** Abstract class that contains the Sword Skill Lifecycle logic and is the parent class to all Sword Skills.
- **[SwordSkillModule](https://github.com/peacefulcraft-network/SwordCraftOnline/blob/master/src/net/peacefulcraft/sco/swordskills/modules/SwordSkillModule.java)** Interface that contains the lifecycle hooks which can be used to interact with and interrupt a Sword Skills' exection.
- **[SwordSkillProvider](https://github.com/peacefulcraft-network/SwordCraftOnline/blob/master/src/net/peacefulcraft/sco/swordskills/SkillProvider.java)** An abstract class that holds the identifying attributes of a Sword Skill. Generally this is linked to an item as Player Sword Skills are 'derived' from items which reside in their Sword Skill Inventory. These are important in the context of Player inventories and Mob configuration.

## Execution Flow
**Setup**  
Each [SwordSkillCaster](https://github.com/peacefulcraft-network/SwordCraftOnline/blob/feat/swordskill_modules/src/net/peacefulcraft/sco/swordskills/SwordSkillCaster.java) has its own `SwordSkillManager` instance that will be instantiated whenever they spawn into the world.

**Skill Instantiation**  
`SwordSkill`s can be instantiated and registered with a `SwordSkillManager` at anytime. Instantiating a `SwordSkill` will immediately register it with the `SwordSkillManager` of the provided `SwordSkillCaster`.

_Module Instantiation_  
`SwordSkill`s often use modules to handle common tasks like combo logic and cooldowns. `SwordSkill`s will instantiate any necessary `SwordSkillModule`s in their constructor and perform the necessary registrations with `SwordSkillManager` to function properly.

**Sword Skill Lifecycle**  
The Sword Skill Lifecycle refers to the execution flow in `SwordSkillManager`, `SwordSkill`s, and `SwordSkillModules`, triggered by game events. The Lifecycle has two possible execution flows; Primary Execution Flow and Support Execution Flow. 

_Primary Execution Flow_  
The Primary Execution Flow will attempt to activate the `SwordSkill`, calling `skillSignature()`, `skillPreconditions()`, `triggerSkill()`, `skillUsed()` in sequence, unless one of the methods `returns false` to stop execution of this `SwordSkill`. The `SwordSkill` will trigger its Module Hooks; `beforeSkillPreconditions()`, `beforeTriggerSkill()` and `afterTriggerSkill()`, for each module registered to it. These hooks will be called in between their respective Primary Execution Flow methods - IE: `beforeSkillPreconditions()` is called before `skillPreconditions()`, but after `skillSignature()`. If any module hook `returns false`, execution of this `SwordSkill` will stop.

1. A `net.peacefulcraft.sco.swordskills.listeners` `Listener` will receive an `Event` from the server.
2. The `Listener` will resolve the `Event` to one or more `SwordSkillManager`s which need to be notified of the `Event`.
3. `SwordSkillManager` will loop through all `SwordSkills` of the applicable [type](https://github.com/peacefulcraft-network/SwordCraftOnline/blob/master/src/net/peacefulcraft/sco/swordskills/SwordSkillType.java), calling their Lifecycle methods (`skillSignature()`, `skillPreconditions()`, `triggerSkill()`, `skillUsed()`). If any of these methods `return false`, execution of this `SwordSkill` is stopped. Note that `skillUsed()` does not return a value and can not terminate execution.
4. Each `SwordSkill` will call the Lifecycle Hooks of its registered modules (`beforeSkillPreconditions()`, `beforeTriggerSkill()` and `afterTriggerSkill()`). If any of these methods `return false`, execution of this `SwordSkill` is stopped. Note that `afterTriggerSkill()` does not return a value and therefore can not terminate execution.
5. Assuming all 7 methods (Primary Lifecycle + Hooks) completed successfully, Primary Execution Flow is complete.

_Support Execution Flow_  
The Support Execution Flow is much simpler than the Primary Flow. The Support Flow is intended for modules that need to listen for game `Event`s. For example, some combos configurations need to know when the `SwordSkillCaster` takes damage so they can reset their counts. This process is handled in the Support Flow. 

The Support Execution Flow consists of one method: `executeSupportLifecycle()`. `SwordSkillManager` will loop through all `SwordSkill`s which have indicated a need to know of a give `Event` [type](https://github.com/peacefulcraft-network/SwordCraftOnline/blob/master/src/net/peacefulcraft/sco/swordskills/SwordSkillType.java) and call this method. There is no way to cancel the Support Lifecycle.

1. A `net.peacefulcraft.sco.swordskills.listeners` `Listener` will receive an `Event` from the server.
2. The `Listener` will resolve the `Event` to one or more `SwordSkillManager`s which need to be notified of the `Event`.
3. `SwordSkillManager` will loop through all `SwordSkills` of the applicable [type](https://github.com/peacefulcraft-network/SwordCraftOnline/blob/master/src/net/peacefulcraft/sco/swordskills/SwordSkillType.java), notifying them of the event and they in turn will loop through any applicable `SwordSkillModules`, calling `executeSupportLifecycle()`

**Lifecyle Overlap**  
Note that it is possible for both the Lifecycle flows to be triggered by one event. `SwordSkillManager` will notify all applicable `SwordSkill`s of an event and if those `SwordSkill`s listen for that `Event` type, and one of the `SwordSkill`'s Modules listen for that `Event` type, both the Primary Lifecycle and the Support Lifecycle will be executed. In this case the Support Lifecycle is executed first, then the Primary Lifecycle is executed.