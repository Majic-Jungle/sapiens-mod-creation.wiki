# Overview

For now, translations in Sapiens are provided via mods.

Translation mods can be found on Steam Workshop (once they become available), or can be installed manually in AppData/Roaming/majicjungle/sapiens/mods.

This documentation focuses on how to create a new translation mod, and also how to properly set up localization support in your own mods.

The built in localizations can be found in GameResources/localizations. To create and work on a new translation, you can copy the en_us directory from there and put it in AppData/Roaming/majicjungle/sapiens/localizations. If you are creating a content mod, and need to provide your own localizations, then it might be a good idea to take a look at the example mod [here](https://github.com/Majic-Jungle/sapiens-mod-creation/tree/master/Examples/bin/localizationAddition-example).

The example shows both how to add a whole new language, and also how to add new strings for existing languages. If you are working on a mod that provides content, you will at least need to provide english localizations for that content. But you can also provide localizations for other languages too, by just creating directories alongside en_us, named for each language. By convention, we should name these directories "languageCode_countryCode", all lower case. eg "de_de", "fr_fr" etc. similar to what is outlined [here](https://www.ibm.com/docs/en/radfws/9.6.1?topic=overview-locales-code-pages-supported), but all lowercase.

The game looks for localizations in 3 places.
1. GameResources/localizations
2. AppData/Roaming/majicjungle/sapiens/mods/*/localizations (for enabled mods)
3. AppData/Roaming/majicjungle/sapiens/localizations

The name of the directory is the unique key used to identify a given locale/language. So if the game finds multiple directories all named "en_us" in different locations, it will append to the existing ones. If a conflict is found, the localizations that are loaded later will be used, and not the earlier ones. So if the built-in English translation for "ui_action_createWorld" is "Create World" and a mod provides English translations, and sets that value to something different, it will win. And if the user has their own localizations in AppData/Roaming/majicjungle/sapiens/localizations, then that will win over everything.

So for testing, it's a good idea to work on new localizations in AppData/Roaming/majicjungle/sapiens/localizations. Once you are happy, you can create a proper mod for it, and move your localizations to the correct place in your mod. Don't forget to actually select your language in the Settings panel in-game. And if you are working on an actual mod, or are trying to get an installed language mod working, don't forget to enable it from the Mods panel in the main menu.

# Debugging

The game will log any missing translations as you play. Many of them are loaded up when you launch the game, but not all, so you might need to play through for a bit to find all of them, or cross check against the vanilla localizations. Missing localizations will be logged to AppData/Roaming/majicjungle/sapiens/mainLog.log when in the main menu, and also AppData/Roaming/majicjungle/sapiens/players/[playerID]/worlds/[worldID]/logs/mainLog.log once a world has loaded.
