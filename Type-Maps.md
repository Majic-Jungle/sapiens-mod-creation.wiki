TypeMaps are used to ensure that world saves remain valid when new types of objects or behaviors are added either by mods or the vanilla game.

The current list of types is saved on the server alongside the world database every time a world is created or loaded, and this list is sent to clients on connect. This way if for example two new mods add new types of objects to an existing world, there won't be a conflict in the ids.

TypeMaps can be created with typeMaps:createMap and added to with typeMaps:insert.

You cannot simply iterate over a typeMap, as some of the values may be invalid, and the indexes are global, so won't start at 1. So to iterate over types, use typeMaps:createValidTypesArray after all types have been added. You also need to ensure that your own types are all added before any vanilla code generates a validTypes array.