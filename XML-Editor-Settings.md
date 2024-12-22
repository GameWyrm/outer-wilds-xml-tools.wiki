# XML Editor Settings

The Settings file lets you view existing languages and view and edit conditions, as well as some other minor settings. You can find it at XML Tools/XML Editor Settings. It has a grey cog icon.

## Languages

The Supported Languages category contains information for all languages you've registered. You should add all languages you plan to actively support while writing all your dialogue and ship logs. For information on creating and populating language files, check the [Languages](https://github.com/GameWyrm/outer-wilds-xml-tools/wiki/Languages) page.

## Conditions

Outer Wilds uses a mechanic called "conditions" to save variables that persist across either the current loop or the whole save file. Conditions can be used to allow dialogue options to appear or change some info in the Ship Log. Conditions are essentially booleans, with a 0 (false) or 1 (true) value. There are two types of conditions:

- Loop Conditions: Will be set to 0 at the end of the current loop
- Persistent Conditions: Will always maintain their values until manually changed

To create a new condition, simply expand the appropriate category and type a value in the "Create new condition" field. You can name conditions whatever you want, but you should use a naming convention like this:

`PREFIX_CONDITION`

You can press the X next to a condition to delete it, but doing so will not actually remove it from any data that uses it. Deleting a condition simply prevents it from being selectable in condition drop-downs.

## Miscellaneous Settings

Currently these largely don't do anything and may be removed. The only one you should edit is Mod Prefix. Your prefix should be an abbreviated form of your mod's name. For example, if your mod is named "Halcyon Nexus Zero", you could use HN0. "Eyes of the Past"? EotP. "Evacuation"? EVAC. The prefix is automatically added to the beginning of certain text fields if you don't do so manually.