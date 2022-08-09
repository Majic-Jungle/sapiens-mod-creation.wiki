# Overview & Installation

For now, translations in Sapiens are provided via mods.

Translation mods can be found on [Steam Workshop](https://steamcommunity.com/app/1060230/workshop/), or can be installed manually in AppData/Roaming/majicjungle/sapiens/mods.

To install a translation mod from Steam Workshop:
- Visit the workshop via [this link](https://steamcommunity.com/workshop/browse/?appid=1060230&browsesort=trend&section=readytouseitems) and make sure you are logged into Steam
- Find the mod you want to install, and hit the green plus "Subscribe" button
- Wait for Steam to download the mod to your PC
- Restart Sapiens
- From the main menu in Sapiens, select "Mods", and enable the mod you have installed by ticking the box next to it
- Hit "Apply", wait for the game to relaunch
- From the main menu in Sapiens, select "Settings", and choose the newly installed language from the "Language" pull down menu at the top

# Creating a Translation Mod
This is how to create a new translation mod, and also how to properly set up localization support in your own mods.

The built in localizations can be found in GameResources/localizations. To create and work on a new translation, you can copy the en_us directory from there and put it in AppData/Roaming/majicjungle/sapiens/localizations. If you are creating a content mod, and need to provide your own localizations, then it might be a good idea to take a look at the example mod [here](https://github.com/Majic-Jungle/sapiens-mod-creation/tree/master/Examples/bin/localizationAddition-example).

The example shows both how to add a whole new language, and also how to add new strings for existing languages. If you are working on a mod that provides content, you will at least need to provide english localizations for that content. But you can also provide localizations for other languages too, by just creating directories alongside en_us, named for each language. By convention, we should name these directories "languageCode_countryCode", all lower case. eg "de_de", "fr_fr" etc. similar to what is outlined [here](https://www.ibm.com/docs/en/radfws/9.6.1?topic=overview-locales-code-pages-supported), but all lowercase.

The game looks for localizations in 3 places.
1. GameResources/localizations
2. AppData/Roaming/majicjungle/sapiens/mods/*/localizations (for enabled mods)
3. AppData/Roaming/majicjungle/sapiens/localizations

The name of the directory is the unique key used to identify a given locale/language. So if the game finds multiple directories all named "en_us" in different locations, it will append to the existing ones. If a conflict is found, the localizations that are loaded later will be used, and not the earlier ones. So if the built-in English translation for "ui_action_createWorld" is "Create World" and a mod provides English translations, and sets that value to something different, it will win. And if the user has their own localizations in AppData/Roaming/majicjungle/sapiens/localizations, then that will win over everything.

So for testing, it's a good idea to work on new localizations in AppData/Roaming/majicjungle/sapiens/localizations. Once you are happy, you can create a proper mod for it, and move your localizations to the correct place in your mod. Don't forget to actually select your language in the Settings panel in-game. And if you are working on an actual mod, or are trying to get an installed language mod working, don't forget to enable it from the Mods panel in the main menu.

To change the displayed language name, or to select a language specific font, you can create/modify the info.lua file which should be located next to the individual localization files at localizations/xx_xx/info.lua. Mods can add their own fonts, though it's tricky to create the required textures and .fnt files. There are a number of built-in fonts, located in GameResources/fonts. Here is an example which specifies the built-in Korean font, to render Korean characters.
```
local info = {
    displayName = "Korean",
    lightFont = "korean",
    titleFont = "korean",
    consoleFont = "korean",
}

return info
```

# Debugging

The game will log any missing translations as you play. Many of them are loaded up when you launch the game, but not all, so you might need to play through for a bit to find all of them, or cross check against the vanilla localizations. Missing localizations will be logged to AppData/Roaming/majicjungle/sapiens/mainLog.log when in the main menu, and also AppData/Roaming/majicjungle/sapiens/players/[playerID]/worlds/[worldID]/logs/mainLog.log once a world has loaded.

# Releasing

If you are releasing localizations as a standalone package, you have two options. One is to simply share the directory you have created, and instruct people to put it in their AppData/Roaming/majicjungle/sapiens/localizations directory.

The other option is to distribute it as a full mod. Have a look at the [Getting Started Instructions](https://github.com/Majic-Jungle/sapiens-mod-creation/wiki/Getting-Started) for how to create a mod package. Create a directory for your mod, create a modInfo.lua file, and a directory with the name "localizations", and then place your "xx_xx" directory inside there.

Place your mod directory in AppData/Roaming/majicjungle/sapiens/mods, and you can then enable, test and upload your mod to Steam Workshop via the in-game buttons in the Mods panel from the main menu.

Once it is on Steam Workshop, for players to use your localizations mod, they first need to subscribe to your mod from within Steam. Then Steam will download the mod automatically. Once the mod has been downloaded, the player will need to restart Sapiens, and then they will see it in the list of available mods on the panel in the main menu. They need to enable it there, restart Sapiens, and it will then be added to the list of languages in-game in the pull down menu under Settings->General.

For more information about releasing Sapiens mods on Steam Workshop, see [Releasing Mods on Steam Workshop](https://github.com/Majic-Jungle/sapiens-mod-creation/wiki/Releasing-Mods-on-Steam-Workshop)
