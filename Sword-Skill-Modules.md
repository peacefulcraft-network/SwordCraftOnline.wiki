A Sword Skill Module is a component written to abstract common Sword Skill logic or behaviors like cooldowns and combos. Sword Skill Modules utilize Lifecycle Hooks and the Support Lifecycle control Sword Skill execution and react to game events.

### Creating a Sword Skill Module.
Modules live in the `net.peacefulcraft.sco.swordskills.modules` package and implement the [`SwordSkillModule` interface](https://github.com/peacefulcraft-network/SwordCraftOnline/blob/master/src/net/peacefulcraft/sco/swordskills/modules/SwordSkillModule.java). See the interface comments and [Sword Skill Lifecycle Documentation](https://github.com/peacefulcraft-network/SwordCraftOnline/wiki/Sword-Skill-Lifecycle) for execution flow.

**Registering Listeners**
A Module must indicate which events it wants to be notified about during the Support Lifecycle. Sword Skills expose the `listenFor` method for this purpose. Simply call this method from the Module's constructor to be notified of events. Below is an example from the `BasicCombo` module which selectively registers for events depending on how it is configured by the SwordSkill. Note that the `listenFor` method is overloaded and that for modules we refer to the one that takes a module as an argument. The other method is only visible to `SwordSkill`s.
```java
public BasicCombo(SwordSkill ss, SwordSkillComboType comboType, double activationThreshold) {
    this.comboType = comboType;
    this.activationThreshold = activationThreshold;

    // Register the combo to reset on damage receive events
    if(
        comboType == SwordSkillComboType.CONSECUTIVE_HITS_WITHOUT_TAKING_DAMAGE
        || comboType == SwordSkillComboType.CUMULATIVE_DAMAGE_WITHOUT_TAKING_DAMAGE
    ) {
        ss.listenFor(SwordSkillType.ENTITY_DAMAGE_ENTITY_RECIEVE, this);
    }
}
```

**Using / Registering a Module**  
`SwordSkill` provides the `useModule()` method for registering Modules. In most cases Modules will be instantiated and registered in the `SwordSkill` constructor, though they can technically be registered and removed at anytime. Below is an example from the `CriticalStrike` Sword Skill. Note that is uses the `TimedCooldown` and `BasicCombo` Modules. Here the references to these Modules are not saved and in most cases that is fine.
```java
public CriticalStrikeSkill(SwordSkillCaster c, long delay, SkillProvider provider, int hitsToTrigger, double damageToDeal) {
	super(c, provider);
	this.delay = delay;
	this.hitsToTrigger = hitsToTrigger;
	this.damageToDeal = damageToDeal;

	this.listenFor(SwordSkillType.ENTITY_DAMAGE_ENTITY_GIVE);
	this.useModule(new TimedCooldown(delay));
	this.useModule(new BasicCombo(this, SwordSkillComboType.CONSECUTIVE_HITS_WITHOUT_TAKING_DAMAGE, hitsToTrigger));
}