# Sapiens Modding Documentation

The game's script files can be found in the GameResources directory within the game's install location. You can modify these directly for testing purposes, but that's not how to make a mod.

To make a new mod, you'll want to create a new directory in AppData/Roaming/majicjungle/sapiens/mods. In there, you can add your modInfo.lua, and directories that mirror the structure of the vanilla GameResources directory. So for a Lua mod, you would add a scripts directory, then maybe create common/material.lua to override some vanilla behavior of the material script.

Resources you place here (within the correct sub-directory shaders/img etc.) will simply get loaded instead of vanilla resources. 

However Lua scripts have a particular format. You create and return an object table, specifying the load order. Then the game will call an onLoad function and pass through the vanilla object.

Mostly onLoad will get called before any vanilla functions, so you can override them and either call your own code before or after. Some vanilla scripts do their initialization immediately when the script is loaded however, which could cause problems. Let me (Dave) know if you hit issues like this, and I'll sort them out in the vanilla code. Also many of the vanilla scripts will have local variables that you really want access to. Let me know and I'll sort that out too.

One other thing to note is that _World_ Mods are installed when you create a world. The UI for turning on and off world mods is in the world creation screen. Once you create a world, any enabled mods are copied to within the world save directory within players/playerID/worldID. From then on, you can't turn them off, or install any other world mods via the UI, though you can do so manually. So if you want to test changes to a world mod within an already created world, you will want to make the changes there, or replace that mod directory with a symbolic link.

Here are some more important topics:

* [Getting Started](https://github.com/Majic-Jungle/sapiens-mod-creation/wiki/Getting-Started)
* [Logging](https://github.com/Majic-Jungle/sapiens-mod-creation/wiki/Logging)
* [Lua Documentation](https://github.com/Majic-Jungle/sapiens-mod-creation/wiki/Lua-Documentation)
* [Localizations](https://github.com/Majic-Jungle/sapiens-mod-creation/wiki/Localizations)
* [Releasing Mods on Steam Workshop](https://github.com/Majic-Jungle/sapiens-mod-creation/wiki/Releasing-Mods-on-Steam-Workshop)
