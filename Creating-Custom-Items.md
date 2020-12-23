For details on the architecture of Item Mapping system, see [this artcile](https://github.com/peacefulcraft-network/SwordCraftOnline/wiki/Item-Mapping).

***
1. Create a new class in `net.peacefulcraft.sco.items` called `[YourItemName]Item`. If the class name does not end with `Item`, it will not work with [`ItemIdentifier`]().
2. Add a constructor that takes an `ItemTier tier` as the first argument and an `Integer quantity` as the second argument. Additional constructors are allowed, but ItemIdentifier will always use this constructor. If it is not there, item generation will not work. For manipulating custom properties on generated items, see `CustomDataHolder.parseCustomItemData()`, or use setters after the item has been `ItemIdentifier.generateItem()`d.
3. - If the item is a normal inventory item, implement the `ItemIdentifier` interface.\
   - else if the item is a sword skill item, implement the `SwordSkillProvider` interface.\
   - else the item is a normal inventory item, but has custom NBT flags, implement the `ItemIdentifier` interface and the `CustomDataHolder` interface.\
   - If the item has temporary values or effects that do not need to be saved passed the item being deleted, implement the `EphemeralAttributeHolder` interface.
4. Example implementation with explanations of how the data/methods are used below;
```java
public class ExampleItem implements CustomDataHolder, EphemiralAttributeHolder, ItemIdentifier {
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
         * Everything is the implementation for CustomDataHolder/SwordSkillProvider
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

        /**
         * Everything is the implementation for CustomDataHolder/SwordSkillProvider
         *
         */
         @Override
         public ItemStack applyEphemeralAttributes(ItemStack item) {
             /**
              * This is the catch-all customization space for items.
              * All properties set here are temporary and will not exist once the Inventory is garbage collected.
              * For persistent attributes, use methods from CustomDataHolder
              */
             return Glow.addGlow(item);
         }

         @Override
         public void parseEphemeralAttributes(ItemStack item) {
             /**
              * If the custom attributes applied mean something, they can be read off here into object properties.
              * In this case the only thing added was a visual effect that means nothing.
              */
         }
}
```