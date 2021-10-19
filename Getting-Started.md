Getting started modding Sapiens only requires a couple of minutes and at least 2 files, modInfo.lua and a "payload" file, the file that's being modified.

To start modding, create a new directory under `AppData/Roaming/majicjungle/sapiens/mods`. This is where your mod lives, and any subdirectories will imitate the vanilla game folder structure. For example, someone making changes to notification sounds (in `scripts/common/notificationSound.lua`) would create a folder within the mod called `scripts/common`, then put the new notificationSound.lua file in there.

In the root of the mod folder is modInfo.lua, which provides metadata about the mod. A basic modInfo file looks like this:

```lua
local modInfo = {
  name = "mod name",
  description = "mod description",
  type = "world or app",
  developer = "you"
}
return modInfo
```

The mod type is important because it determines how your mod is loaded. On world creation, any enabled world mods are enabled in the new world, and can't be changed or removed later. World mods affect in-game things, like world generation, or adding new types of objects or behaviors, and should always be used for anything that might need to store or load state in a world save. App mods are for more basic look and feel, UI, and simple tweaks, and can be toggled by players freely.

You can add other properties like `preview`, `version`, and `website` to the modInfo file. Preview images should be at least 100x100. Smaller sizes will work but might have some visual issues. A full modInfo example file can be found [here](https://github.com/Majic-Jungle/sapiens-mod-creation/blob/master/Examples/bin/BlueUI-Lua-app-example/modInfo.lua).

### Logging and Console

For quickly seeing values you've changed, the `mj:log()` function logs values to the game's logfiles. Sitting in the main menu, you'll find that mj:log logs to `AppData/Roaming/majicjungle/sapiens/mainLog.log`, but once a world is loaded they end up in `AppData/Roaming/majicjungle/sapiens/players/*/worlds/*/logs/mainLog.log`.

Pressing `c` opens the in-game console, you can mjrequire files and mj:log, which logs to the console.

[More information on Logging](https://github.com/Majic-Jungle/sapiens-mod-creation/wiki/Logging)

### mjrequire
The `mjrequire` keyword is similar to other "require" or "include" calls, and the root directory for the require paths is the game's scripts directory, under the `GameResources` folder in the install location. Note that the .lua file extension is not included in the module name.

```lua
local typeMaps = mjrequire "common/typeMaps"
```
<br>

### TypeMaps

TypeMaps are a common way for stored data in Sapiens to be organized and accessed. They can be created by requiring "common/typeMaps" and calling the `createMap` function, passing in a name and a table to start with.

[More information on Type Maps](https://github.com/Majic-Jungle/sapiens-mod-creation/wiki/Type-Maps)

<br>
<br>

That's it with the Getting Started Guide (for now), feel free to poke around the examples in this repository or start exploring the codebase at your own pace! This wiki includes documentation for most files in the game, anything that's not covered should be able to be figured out relatively easily.