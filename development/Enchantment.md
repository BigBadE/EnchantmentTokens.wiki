Making an enchantment is a pretty simple, yet flexible process.
Your enchantment class must extend CustomEnchantment, but may directly extend BaseEnchantment.

The CustomEnchantment constructor is like this:

Key, Icon, Name

Name is shown in the item lore, enchantment menu, and signs.

The Icon is used for the CustomEnchant command.

The Namespace should be in the constructor for your enchantment.

You then have to set the item target. You should call
EnchantmentBase#setTarget()

You can either implement ITargetWrapper, or make a new EnchantmentTargetWrapper or MaterialTargetWrapper.

EnchantmentTargetWrapper is used for EnchantmentTypes. Directly set the type for old item types (TOOL, ALL, etc...)
Use a string name for new types ("crossbow", "trident")

MaterialTargetWrapper is for materials, mostly used for shields. Any items added after 1.8 should have string names, and not materials.

The next step is setting up event listeners and configuration values.

See [[Enchantment Listeners|EnchantmentListener.md]] and [Configuration](Configuration.md)
