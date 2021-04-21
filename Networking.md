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
CyanTriggers can define synced [Global variables](Variables#global-variable). These variables will be saved (serialized) and set to all players in the instance. 

## Continuous Sync
In continuous mode (Legacy syncing), all variables will be saved periodically, multiple times per second. This saving will happen even when the data has not changed. If you are the owner of an object with synced variables, only your client will get the PreSerialization event. You can use this event to ensure proper data is in your synced variables. If you are not the owner of an object, when your client receives new synced data, the OnDeserialization event will execute. You can use this to check the values of synced data. Note this is done automatically for synced variables with the OnVariableChanged event. 

## Manual Sync
VRChat will soon introduce a new mode for syncing called Manual Sync. This is currently in open beta. CyanTriggers will work with this SDK, but more features are planned to make syncing easier. When working with manual sync, changing a variable will not immediately send the data to all clients. You must also have the RequestSerialization action to ensure that VRChat knows to save all variables for the CyanTrigger. See [VRChat’s documentation](https://docs.vrchat.com/docs/udon-networking) for this new networking mode.