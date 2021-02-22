Most of the log files are stored within the individual world directories.

There are some logs in AppData/roaming/sapiens/ and these are only used when no world is loaded. Once you load up a world, it's all redirected to the files in AppData/roaming/sapiens/players/playerID/worlds/worldID/logs.

Each game thread has its own log file. 
The main 3 are 
* mainLog.log: the main thread which handles UI, events, rendering, player movement etc.
* logicLog.log: the client game logic thread which does a lot of the animation, loading in of terrain and game objects, communication with the server
* internalServerLog.log: all the server-side stuff. If you're connecting to a multiplayer server this would be empty. A standalone server writes to server.log instead

There are also 4 pathfinding logs, one for each pathfinding thread. Which pathfinding thread gets used is random, so you have to consolidate these if you're looking for something.

And the particle engine has its own thread also.

If you wish to print something to the log, use mj:log(), and it will go to the output file assigned to the current thread. If you're overriding anything in scripts/common/, then it might not be immediately clear which log file will get the output, given that code can be used on any thread. But the way the game has been split client/server and main/logic should hopefully make sense pretty quick.

as well as mj:log there is:
* mj:warn just prints WARNING first
* mj:error prints ERROR and a backtrace
* mj:objectLog(objectID, ...) prints out the message only if the "debug object" matches

for mj:objectLog, there is an option in the game menu that turns on debug mode. With that enabled, new buttons appear in the UI when you select any object in the world. If you click the debug button for that object, it logs all of the details about that object to every log, and is now set to be the target object for objectLog. These mj:objectLogs are scattered throughout the code base, in particular around the sapiens AI, so this is useful for tracking exactly what one particular sapien is doing.