EnchantmentTokens has built-in support for Skript enchantments.

#The Skript module is still in development. Bugs happen!

Making an enchantment:
```
on Skript start:
    set {_enchant} to a new custom enchantment named "Test" with an icon of command block
	set the target of Test to "Tool"
    set the min level of Test to 3
    set the max level of Test to 5
    set the conflict of Test to minecraft:fortune
```
You can also use "set the target of Test to a shield" or other item types instead of enchantment types

Listening to events:
```
on "block break" for Test:
	send "Test" to event-player
```
Skript-mirror is recommended for better control over the event.