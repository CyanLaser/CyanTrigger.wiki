There are multiple concepts used for networking in CyanTriggers and Udon itself. While this area will cover the basics, it is best to also check VRChat’s official documentation on this subject. Link to [VRChat’s networking Docs](https://docs.vrchat.com/docs/networking).

# Broadcast types
In CyanTriggers, every Event has a [broadcast type](CyanTrigger-Interface#event-header). The default broadcast type is Local, which is not networked to other clients. There are two other broadcast types which are networked:
- Send to All
This broadcast type will tell everyone in the instance to execute the actions of this event. 
- Send to Owner
This broadcast type will tell only the Owner of the object to execute the actions of this event. No one else will execute the actions. 
Using these networked broadcast types allows for users to coordinate events with other users in the room. 

# Ownership
Every GameObject has an owner. By default, the owner of an object will be the master of the instance. For pickups, the owner will be the last person to hold the item. The only other way to change the owner of an object, is to set it in Udon or CyanTriggers using the Networking.SetOwner action. Ownership of a GameObject is only important for networking related items, such as Position sync and Synced Variables. Only the Owner of an object can update the synced position of that object. The owner is also the only player that can modify synced variables and have the value sent to all other players. 

# Synced Variables
CyanTriggers can define synced [Global variables](Variables#global-variable). These variables will be saved (serialized) and set to all players in the instance. If you are the owner of an object, before the synced variables are serialized, the PreSerialization event will be called. When serialization has finished, PostSerialization will be called with the results on if everything was successful or if anything failed. On all remote clients, OnDeserialization will be called when new variable data is received. You can use this event to check for variable updates. Note that OnVariableChanged will be called automatically even when a synced variable is changed over the network.

## Continuous Sync
In continuous mode (Legacy syncing), all variables will be saved periodically, multiple times per second. This saving will happen even when the data has not changed. This mode of syncing is best for variables that change often, like an object's position. If the GameObject has the VRC_ObjectSync component as well, then the CyanTrigger and UdonBehaviours are required to be set to Continuous Sync.

## Manual Sync
When working with manual sync, changing a variable will not immediately send the data to all clients. You must also have the RequestSerialization action to ensure that VRChat knows to save all variables for the CyanTrigger. See [VRChat’s documentation](https://docs.vrchat.com/docs/udon-networking) for this new networking mode.

## Manual With Auto Requests
CyanTriggers provide an option for auto requesting serialization whenever a synced variable has changed. This way you can add actions as if working with continuous sync, but have the benefits of using Manual Sync.