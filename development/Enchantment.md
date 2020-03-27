Making an enchantment is a pretty simple, yet flexible process.
Your enchantment class must extend CustomEnchantment, but may directly extend BaseEnchantment.

The CustomEnchantment constructor is like this:

Key, Name, Icon

Name is shown in the item lore, enchantment menu, and signs.

The Icon is used for the CustomEnchant command.

The Namespace should be set to the name of the addon.

You then have to set the item target. You have two options:
EnchantmentBase#addTargets()
EnchantmentBase#setTarget()

setTarget allows you to set what your enchantment can target. You can either implement ITargetWrapper,
or make a new EnchantmentTargetWrapper or MaterialTargetWrapper.

EnchantmentTargetWrapper is used for EnchantmentTypes. Directly set the type for old item types (TOOL, ALL, etc...)
Use a string name for new types ("crossbow", "trident")

MaterialTargetWrapper is for materials, mostly used for shields. Any items added after 1.8 should have string names, and not materials.

The next step is setting up event listeners and configuration values.

See [Enchantment Listeners](EnchantmentListener.md) and [Configuration](Configuration.md)
