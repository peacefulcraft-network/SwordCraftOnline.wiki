For details on the architecture of Item Mapping system, see [this artcile](https://github.com/peacefulcraft-network/SwordCraftOnline/wiki/Item-Mapping).

***
1. Create a new class in `net.peacefulcraft.sco.items` called `[YourItemName]Item`. If the class name does not end with `Item`, it will not work with [`ItemIdentifier`]().
2. Add a constructor that takes an `ItemTier tier` as the first argument and an `Integer quantity` as the second argument. Additional constructors are allowed, but ItemIdentifier will always use this constructor. If it is not there, item generation will not work. For manipulating custom properties on generated items, see `CustomDataHolder.parseCustomItemData()`, or use setters after the item has been `ItemIdentifier.generateItem()`d.
3. If the item is a normal inventory item, implement the `ItemIdentifier` interface.
   If the item is a sword skill item, implement the `SwordSkillProvider` interface.
   If the item is a normal inventory item, but has custom NBT flags, implement the `ItemIdentifier` interface and the `CustomDataHolder` interface.
4. Example implementation with explanations of how the data/methods are used below;
```java
public class ExampleItem implements ItemIdentifier, CustomDataHolder {
        @Override
        /** Set to ItemMeta.displayName **/
	public String getName() { return ""; }

        /** Set to ItemMeta.setLore()**/
	@Override
	public ArrayList<String> getLore() { return new ArrayList<String>(); }

        /** Material for the ItemStack **/
	@Override
	public Material getMaterial() { return Material.RED_STAINED_GLASS_PANE; }

        /**
            How many items were / to put in the item stack.
            Optional overridden with ItemIdentifier.generateItem();
        **/
	private Integer quantity;
		@Override
		public Integer getQuantity() { return this.quantity; }

		@Override
		public void setQuantity(Integer quantity) { this.quantity = quantity; }

        /** Allowed item tiers **/
	@Override
	public ItemTier[] getAllowedTiers() { return new ItemTier[]{ ItemTier.COMMON }; }

        /** Tier for this item. This item only has one tier so this is set statically. **/
	@Override
	public ItemTier getTier() { return ItemTier.COMMON; }

        /** Indicate to inventory / drop listeners whether this item can be dropped **/
	@Override
	public boolean isDroppable() { return false; }

        /** Indicate to inventory listener whether this item can be moved around **/
	@Override
	public boolean isMovable() { return false; }

        /** Requisite constructor **/
	public ExampleItem (ItemTier tier, Integer quantity) {
		this.quantity = quantity;
	}

        /**
         * Everything below this point is for CustomDataHolder/SwordSkillProvider implementations
         *
         */

        /** SwordSkillProvider only: Ability type.
        @Override
	public SwordSkillType getType() { return SwordSkillType.PASSIVE; }

        /** SwordSkillProvider only: Returns registered SwordSkillProvder for this skill */
	@Override
	public SwordSkill registerSwordSkill(SwordSkillCaster caster) {
                // Obviously only need the allowed tiers for this item.
                // SwordSkills may also vary by level or other custom attributes from NBT data
		switch (this.tier) {
			case UNCOMMON:
				return new CriticalStrikeSkill(caster, 5000, this, 3, 4);
			case RARE:
				return new CriticalStrikeSkill(caster, 5000, this, 3, 5);
			case LEGENDARY:
				return new CriticalStrikeSkill(caster, 5000, this, 3, 7);
			case ETHEREAL:
				return new CriticalStrikeSkill(caster, 5000, this, 3, 10);
			case GODLIKE:
				return new CriticalStrikeSkill(caster, 5000, this, 3, 12);
			default:
				return new CriticalStrikeSkill(caster, 5000, this, 3, 3);
		}
	}

        /** Returns a JSON object with the custom NBT values of this item */
	@Override
	public JsonObject getCustomData() {
		JsonObject json = new JsonObject();
		json.addProperty("level", this.level);
		return json;
	}

        /** Sets the custom NBT values of this item based on the provided JsonOject */
	@Override
	public void setCustomData(JsonObject data) {
		this.level = data.get("level").getAsInt();
	}

        /** Extracts custom NBT values from an instance of this item */
	@Override
	public void parseCustomItemData(ItemStack item) {
		NBTItem nbti = new NBTItem(item);
		this.level = nbti.getInteger("level");
	}

        /** Sets custom NBT values for an instance of this item when it is being generated */
	@Override
	public ItemStack applyCustomItemData(ItemStack item, JsonObject data) {
		NBTItem nbti = new NBTItem(item);
		nbti.setInteger("level", data.get("level").getAsInt());
		return nbti.getItem();
	}
}
```