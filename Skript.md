EnchantmentTokens has built-in support for Skript enchantments.

#This is still in development. Bugs are guaranteed!

Making an enchantment:
```
on Skript start:
    set {_enchant} to a new custom enchantment named "Test" with an icon of command block
	set the target of Test to "Tool"
```
You can also use "set the target of Test to shield" or other item types instead of enchantment types

Listening to events:
```
on "block break" for Test:
	send "Test" to event-player
```