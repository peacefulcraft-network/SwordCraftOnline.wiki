## SkillProvider
SwordSkills derive their skills from SwordSkillProvider. In game these are the items that users can equip and dequip from their SwordSkillInventory. Programatically, SwordSkillProvider live in the `net.peacefulcraft.sco.items` package. These classes extend SwordSkillProvider and follow the naming convention [SkillName]Item.

## SwordSkill
SwordSkills are abilities that Entities can posses. When equipped, these abilities can be passive, triggered, or manually activated by the player. SwordSkills implement the abstract class SwordSkill and reside in `net.peacefulcraft.sco.swordskills` package. While most SwordSkills are written to be applied to Players, they can be held by Players, Mobs, and NPCs.

## Creating a Sword Skill
An example item is implemented at the bottom of the page so if the numbered steps are unclear, reference the example.

1. Create a new class in `net.peacefulcraft.sco.swordskills` and with the name of the skill being created. Extend the super class `SwordSkill`. Call `SwordSkill's` constructor with `super(SCOPlayer s, long cooldown (ms), SwordSkillProviderp)`. The skill provider should be the `SwordSkillProvider` for this SwordSkill (step 6 if it doesn't exist yet). Use `this.listenFor()` to notify the `SwordSkillManager` which `Event`s should be forwarded to this Sword Skill. Instantiate and `useModule()` and necessary modules. (See below for an example implementation).
2. Implement the `skillSignature(Event ev)` method. This method should return true if the passed event is something that the skill needs to trigger on. IE, player is holding a wooden sword.
3. Implement the `skillPreconditions()` method. This is the final check before the skill logic is executed. This is intended for any player-activation related checks - IE: if the player needs to have a certain amount of health or be within a certain radius of something. Many skills may not need this step and can just return true.
4. Implement the `triggerSkill(Event ev)` method. This is where skill logic is actually implemented. Any sort of buffs, tasks, or changes to events (IE; damage increases), happen here.
5. Implement the `skillUsed()` method. This method is called after the SwordSkill has finished executing and can be used for things like exhaustion effects.
6. Create the SwordSkillProvider, following the [Creating Custom Items](https://github.com/peacefulcraft-network/SwordCraftOnline/wiki/Creating-Custom-Items) documentation.
7. The sword skill should not be equipable in the sword skill inventory.

## SwordSkillComboType
| ComboType | Descrption |
|-----------|------------|
| `CONSECUTIVE_HITS_WITHOUT_TAKING_DAMAGE` | Player must score `activationThreshold` many hits without taking any damage | 
| `CONSECUTIVE_HITS_IGNORE_TAKEN_DAMAGE` | Player must score `activationThreshold` many hits. It is not reset if damage is taken |
| `CUMULATIVE_DAMAGE_WITHOUT_TAKING_DAMAGE` | Player must score `activationThreshold` damage without receiving damage |
| `CUMULATIVE_DAMAGE_IGNORE_TAKEN_DAMAGE` | Player must score `activationThreshold` damage. It is not reset if damage is taken |

## SwordSkill
```Java
public class CriticalStrikeSkill extends SwordSkill{
	
	private long delay;
	private double damageToDeal;
	private double hitsToTrigger;

	public CriticalStrikeSkill(SwordSkillCaster c, long delay, SwordSkillProvider provider, int hitsToTrigger, double damageToDeal) {
		super(c, provider);
		this.delay = delay;
		this.hitsToTrigger = hitsToTrigger;
		this.damageToDeal = damageToDeal;

		this.listenFor(SwordSkillType.ENTITY_DAMAGE_ENTITY_GIVE);
		this.useModule(new TimedCooldown(delay));
		this.useModule(new BasicCombo(this, SwordSkillComboType.CONSECUTIVE_HITS_WITHOUT_TAKING_DAMAGE, hitsToTrigger));
	}

	@Override
	public boolean skillSignature(Event ev) {
		// Skill only requires an item be equipped in player's sword skill inventory
		// No physical checks required
		return true;
	}

	@Override
	public boolean skillPreconditions(Event ev) {
		// No extra checks required
		return true;
	}
	
	@Override
	public void triggerSkill(Event ev) {
		EntityDamageByEntityEvent ede = (EntityDamageByEntityEvent) ev;
		ede.setDamage( ede.getFinalDamage() + damageToDeal);
		((Player) ede.getDamager()).sendMessage("Critial Hit!");
	}

	@Override
	public void skillUsed() {
		// No cleanup steps required		
	}

	@Override
	public void unregisterSkill() {
		// No player data changes. No unregister.
	}
}
```