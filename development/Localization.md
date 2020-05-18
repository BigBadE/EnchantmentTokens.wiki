First you have to shade in the lang files, they should be named (addon name)-(language code)_(region code).properties

Example: enchantmenttokens-en_US.properties

You can view the default ones at https://github.com/BigBadE/EnchantmentTokensLocalization.

Create a new instance of TranslatedStringMessage with the key, this should not be stored unless it uses Locale#getDefault().

The locale is required, you can either get the locale from the EnchantmentPlayer (suggested),
or from Locale.getDefault() (should be used in cases where a message doesn't go to one player).

The translated string is gotten from the TranslatedStringMessage#translate(String...) method. The arguments are optional, 
they will replace any placeholders (%s) in the string.

The & symbol can be used for colors, make sure to follow the MC color code formatting.

TranslatedPriceMessage should be used for all prices, do NOT assume the server is using gems, cash, or levels.

It automatically loads the required symbols for every language into memory on start. Objects should not be stored, and requires one argument (the price).