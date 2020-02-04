## SkillProvider
SwordSkills derive their skills from SkillProviders. In game these are the items that users can equip and dequip from their SwordSkillInventory. Programatically, SkillProviders live in the `net.peacefulcraft.sco.items` package. These classes extend SkillProvider and follow the naming convention [SkillName]Item. The inventory loader relies on that convention being followed and may through errors when saving or loading inventories if a skill does not adhere.

## SwordSkill
SwordSkills are abilities that Entities can posses. When equipped, these abilities can be passive, triggered, or manually activated by the player. SwordSkills implement the abstract class SwordSkill and reside in `net.peacefulcraft.sco.swordskills` package. While most SwordSkills are written to be applied to Players, they can be held by Players, Mobs, and NPCs.

## Creating a Sword Skill
An example item is implemented at the bottom of the page so if the numbered steps are unclear, reference the example.

1. Create a new class in `net.peacefulcraft.sco.swordskills` and with the name of the skill being created. Extend the super class `SwordSkill`. Call `SwordSkill's` constructor with `super(SCOPlayer s, long cooldown (ms), SkillProvider p)`. The skill provider should be the SkillProvider for this SwordSkill (step 6 if it doesn't exist yet). To setup combo tracking, use `setupComboTracking( SwordSkillComboType comboType, double activationThreshold )`. See below for more details on how combo tracking works.
2. Implement the `skillSignature(Event ev)` method. This method should return true if the passed event is something that the skill needs to trigger on. IE, player is holding a wooden sword. This should not contain combo logic or cooldown logic - that is handled elsewhere. If this method returns false, the skill will not execute.
3. Implement the `canUseSkill()` method. This is the final check before the skill logic is executed. Any final checks and accumulation thresholds should be done here. If this method is being called, then the skill is not on cooldown and the combo threshold has been met. Many skills may not need this step and can just return true.
4. Implement the `triggerSkill(Event ev)` method. This is where skill logic is actually implemented. Any sort of buffs, tasks, or changes to events (IE; damage increases), happen here.
5. Implement the `markSkillused()` method. This method is called after the SwordSkill has finished executing and can be used for things like exhaustion effects.
6. Create a new class in `net.peacefulcraft.sco.items` that follows the [SkillName]Item naming convention and have it it extend SkillProvider from `net.peacefulcraft.sco.swordskills`.
7. Call the SkillProvider constructor from the new item's constructor. Usually that looks like this.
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

## SkillProvider
```Java
/**
 * Common Critical Strike - Flint
 * When the player scores 3 consecutive hits without taking any damage,
 * they will deal an additional 3 points of damage on the 3rd hit. The ability
 * will then go on a 5 second cooldown.
 */
public class CriticalStrikeItem extends SkillProvider{

	public CriticalStrikeItem(int level, ItemTier tier) {
		super("Critical Strike", level, tier, null, Material.FLINT);
	}

	@Override
	public void registerSkill(SCOPlayer s) {
		CriticalStrikeSkill cs = new CriticalStrikeSkill(s, 5000, (SkillProvider) this, 3, 4);
		s.getSwordSkillManager().registerSkill(SwordSkillType.ENTITY_DAMAGE_ENTITY, cs);
		
		// add variance based on item tier and/or level
	}

}
```
## SwordSkill
```Java
public class CriticalStrikeSkill extends SwordSkill{
	
	private double damageToDeal;
	
	public CriticalStrikeSkill(SCOPlayer s, long delay, SkillProvider provider, int hitsToTrigger, double damageToDeal) {
		super(s, delay, provider);
		setupComboTracking(SwordSkillComboType.CONSECUTIVE_HITS_WITHOUT_TAKING_DAMAGE, hitsToTrigger);
		
		this.damageToDeal = damageToDeal;
	}

	@Override
	public boolean skillSignature(Event ev) {
		// Skill only requires an item be equipped in player's sword skill inventory
		// No physical checks required
		return true;
	}

	@Override
	public void triggerSkill(Event ev) {
		EntityDamageByEntityEvent ede = (EntityDamageByEntityEvent) ev;
		ede.setDamage( ede.getDamage() + damageToDeal);
	}

	@Override
	public boolean canUseSkill() {
		// No extra checks required
		return true;
	}

	@Override
	public void markSkillUsed() {
		// No cleanup steps required		
	}
}
```