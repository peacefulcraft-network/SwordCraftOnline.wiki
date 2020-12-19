## SkillProvider
SwordSkills derive their skills from SwordSkillProvider. In game these are the items that users can equip and dequip from their SwordSkillInventory. Programatically, SwordSkillProviderlive in the `net.peacefulcraft.sco.items` package. These classes extend SwordSkillProviderand follow the naming convention [SkillName]Item. The inventory loader relies on that convention being followed and may through errors when saving or loading inventories if a skill does not adhere.

## SwordSkill
SwordSkills are abilities that Entities can posses. When equipped, these abilities can be passive, triggered, or manually activated by the player. SwordSkills implement the abstract class SwordSkill and reside in `net.peacefulcraft.sco.swordskills` package. While most SwordSkills are written to be applied to Players, they can be held by Players, Mobs, and NPCs.

## Creating a Sword Skill
An example item is implemented at the bottom of the page so if the numbered steps are unclear, reference the example.

1. Create a new class in `net.peacefulcraft.sco.swordskills` and with the name of the skill being created. Extend the super class `SwordSkill`. Call `SwordSkill's` constructor with `super(SCOPlayer s, long cooldown (ms), SwordSkillProviderp)`. The skill provider should be the `SwordSkillProvider` for this SwordSkill (step 6 if it doesn't exist yet). Use `this.listenFor()` to notify the `SwordSkillManager` which `Event`s should be forwarded to this Sword Skill. Instantiate and `useModule()` and necessary modules. (See below for an example implementation).
2. Implement the `skillSignature(Event ev)` method. This method should return true if the passed event is something that the skill needs to trigger on. IE, player is holding a wooden sword.
3. Implement the `skillPreconditions()` method. This is the final check before the skill logic is executed. This is intended for any player-activation related checks - IE: if the player needs to have a certain amount of health or be within a certain radius of something. Many skills may not need this step and can just return true.
4. Implement the `triggerSkill(Event ev)` method. This is where skill logic is actually implemented. Any sort of buffs, tasks, or changes to events (IE; damage increases), happen here.
5. Implement the `skillUsed()` method. This method is called after the SwordSkill has finished executing and can be used for things like exhaustion effects.
6. Create a new class in `net.peacefulcraft.sco.items` that follows the [SkillName]Item naming convention and have it it extend SwordSkillProviderfrom `net.peacefulcraft.sco.swordskills`.
7. Call the SwordSkillProvider constructor from the new item's constructor. Usually that looks like this.
```Java
super("My Sword Skill", level, tier, lore, Material.FLINT);
```
Unfortunately Java requires that any calls to `super()` must be the first line of any constructor. This can be an issue for instantiating things like item lore which may vary depending on item level and require use of an if statement. All values passed in `super()` can be later modified through setters so if there are any values that fall into this case, just set them to null and call the appropriate setter afterwards.
8. Implement `registerSkill(SCOPlayer s)`. This method should register all related SwordSkills to the provided Player's SowrdSkillManager.

## Registering a SwordSkill
All SwordSkills need to be registered with the `SwordSkillRegistry`, similar to how commands and event listeners need registered with Spigot. Go to `SwordSkillRegistry` in `net.peacefulcraft.sco.storage` and add a `registerSwordSkill()` call. The first argument is the `SkillIdentifier` for a given variant of that skill. The second argument is whether the skill is enabled or not.
```Java
this.registerSwordSkill(new SwordSkillProvider(level, ItemTier.x).getId(), true)
```

## SwordSkillComboType
| ComboType | Descrption |
|-----------|------------|
| `CONSECUTIVE_HITS_WITHOUT_TAKING_DAMAGE` | Player must score `activationThreshold` many hits without taking any damage | 
| `CONSECUTIVE_HITS_IGNORE_TAKEN_DAMAGE` | Player must score `activationThreshold` many hits. It is not reset if damage is taken |
| `CUMULATIVE_DAMAGE_WITHOUT_TAKING_DAMAGE` | Player must score `activationThreshold` damage without receiving damage |
| `CUMULATIVE_DAMAGE_IGNORE_TAKEN_DAMAGE` | Player must score `activationThreshold` damage. It is not reset if damage is taken |

## SwordSkillProvider
```Java
/**
 * Common Critical Strike - Flint
 * When the player scores 3 consecutive hits without taking any damage,
 * they will deal an additional 3 points of damage on the 3rd hit. The ability
 * will then go on a 5 second cooldown.
 */
public class CriticalStrikeItem extends SwordSkillProvider{

	public CriticalStrikeItem(int level, ItemTier tier) {
	    super("Critical Strike", level, tier, null, Material.FLINT);
	}

	@Override
	public void registerSkill(SCOPlayer s) {
            new CriticalStrikeSkill(c, this.cooldown, (SwordSkillProvider) this, 3, this.damage);
	}

}
```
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