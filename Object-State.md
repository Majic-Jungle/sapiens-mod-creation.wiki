Game objects in Sapiens can be either transient or stored.

Transient objects don't store any state in the database, they are generated independently on both the server and client as needed, and are not sent across the network. This includes much of the scenery, basically anything static that is spawned as you explore - plants, trees, branches, rocks.

Once the player queues up an order or otherwise does any action which requires that some modification to an object must be saved, it is converted to a stored object. This happens automatically engine-side whenever saveObject is called, and in a few other cases. saveObject is automatically called whenever you change sharedState.

Some objects are also created as stored objects to start with, eg. sapiens, mobs, as they inherently have dynamic state.

Stored objects have two kinds of server-side state: private and shared. Both are saved to the database whenever saveObject is called. privateState stays server-side, so should be used to limit network usage where possible. sharedState is sent to all clients with a playerPosition within a predefined radius (currently 2km) when saveObject is called.

privateState can be modified directly. sharedState must use the set() or remove() methods from serverGameObjectSharedState.lua. This is because the server tracks deltas and only sends through what has changed. Setting any sharedState value directly doesn't result in an error message, but will cause bugs on the client as state goes out of sync, so don't do that.