First have a look at the [Getting Started Instructions](https://github.com/Majic-Jungle/sapiens-mod-creation/wiki/Getting-Started) for how to create a mod package.

Make sure to place your mod directory in AppData/Roaming/majicjungle/sapiens/mods, and you can then enable, test and upload your mod to [Steam Workshop](https://steamcommunity.com/workshop/browse/?appid=1060230&browsesort=trend&section=readytouseitems) via the in-game buttons in the Mods panel from the main menu.

Once it is on Steam Workshop, for players to use your mod, they first need to subscribe to your mod from within Steam. Then Steam will download the mod automatically. Once the mod has been downloaded, the player will need to restart Sapiens, and then they will see it in the list of available mods on the panel in the main menu. 

For "app" mod types, they can enable it directly from the main menu, reload, and the mod will be applied. For localization mods, they need to then select the language in the settings menu.

For "world" mod types, players need to enable the mod when creating a new world. On the "Create World" screen where all the sliders are, there is a Mods button, that allows players to enable any installed world mods. Those mods are then copied across into the world directory, so that incoming updates or unsubscribing from mods won't break any existing worlds.

There is currently no built in UI functionality to add, update, or remove world mods from existing worlds. However this is possible manually by adding or removing mods directly in the world save directory at AppData/Roaming/majicjungle/sapiens/players/[playerID]/worlds/[worldID]/mods, and then also adding or removing it from the world's enabledMods list in the world's config.xml.