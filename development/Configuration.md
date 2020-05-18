Any field annotated with @ConfigurationField is automatically loaded from the configuration.

For the main EnchantmentAddon class, this is loaded from the base file.

For most classes, it is inside the (name) section.

the value of the field is the default value.

The annotation has a "location" value. This can be used for subsections. For example:

@ConfigurationField(location = "test", name = "value")
String testValue = "testing"

Will check (name).test for the key "value", if it is not there it will set it to "testing".

NOTE: This will NOT be saved on server stopping. 
If you would like to have more control setting/parse values, such as parsing a string into a material, 
use EnchantmentBase#loadConfig().

If you have to get the section, use a ConfigurationField with a type of ConfigurationSection and set it that way.
Ex:
@ConfigurationField
ConfigurationSection section;

Changing the value of the field will NOT update the configuration unless it is done in loadConfig(),
Use ConfigurationTypes to get/set configuration values (for type/null safety).
Ex:
new ConfigurationTypes(10).getValue("number", section);

Where 10 is the default value, "number" is the name of the configuration field, and section is the ConfigurationSection.