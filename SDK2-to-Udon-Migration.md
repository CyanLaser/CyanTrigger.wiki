# SDK2 to SDK3 (Udon) project Migration
Since CyanTrigger is similar to SDK2's VRC_Trigger, it is possible to convert SDK2 projects into SDK3. Not everything will migrate cleanly. Please consider the risks before trying to migrate a project.

Currently the Migration system is only [available on my Patreon](https://www.patreon.com/posts/57051511), but as more features are added, it will be released for free.

**This page and the migration tool are works in progress!** 

# SDK2 Items That Will Be Migrated

### VRC_Trigger
- All Trigger Event types. 
  - Some events may not be converted directly but are a combination of events and actions to achieve the same results. These will not be as easy to edit, but will have comments indicating what they were converted from.
- Most Trigger Actions
  - SendRPC - Depending on the target action, some SendRPC types are not supported
  - PlayAnimation - Legacy Animations are not supported in SDK3.
  - SpawnObject - Spawned objects in Udon cannot be synced. If sync is needed, this will need to be manually converted to using an ObjectPool.
- Randomized Actions
- Broadcast gating
  - Anyone, Owner, Master
  - Owner is determined by the CyanTrigger's owner instead of the receivers with VRC_Trigger. 
- Broadcast Type
  - Local and Everyone is supported
  - Buffering is not supported

### VRC Components
- Avatar Pedestal
- Object Sync
  - Position Sync only. Animation sync is not supported. 
- Pickup
- Pipeline manager
- Player Mods
  - Speed and Jump mods only
- Portal Maker
- Scene Descriptor
- Scene Reset Position
- Spatial Audio Source
- Station (Chair)
  - Enter/Exit triggers are not properly converted
- UI Shape

### Non VRC Items
- Animation Events
  - ExecuteCustomTrigger animation events will automatically be converted to SendCustomEvent
- Standard Assets
  - FollowTarget
  - LookatTarget
    - Note that due to an Udon bug, look at speed will not be accurate and will need manual adjusting.


# SDK2 Items That Cannot Be Migrated
Note that CyanTrigger and SDK3 does not support everything that was allowed in SDK2. See the following list of items that **CANNOT** be migrated cleanly:

### VRC_Trigger
- VRC_Trigger Buffered Actions
  - CyanTrigger does not support SDK2's VRC_Trigger buffered actions. This means that converted worlds will not have any late joiner support.
- Owner is determined by the CyanTrigger's owner instead of the receivers with VRC_Trigger. 
- SpawnObject Action - Spawned objects in Udon cannot be synced. If sync is needed, this will need to be manually converted to using an ObjectPool.

### VRC Components
These components will not be convert to CyanTrigger. This may change in the future.
- Animation Sync
- Audio Bank
- Combat System
- Custom Renderer Behaviour
- Data Storage
- Destructible Standard
- Juke Box
- Midi
- OSC
- Panorama
- Player Audio Overrides
- Scene Smooth Shift
- Slide Show
- Video Players
- Legacy Components

### Non VRC Items
- Standard Assets
  - Standard Assets are not whitelisted in SDK3. 
- Legacy Animation
  - VRChat removed the legacy "Animation" component from the SDK3 whitelist. All legacy animations will need to be converted to Animators and Animator controllers.
- Animation Events
  - [SDK3 introduces a Animation Event whitelist.](https://docs.vrchat.com/docs/animation-events) Animation events that do not target UdonBehaviour.SendCustomEvent will most likely be stripped out. 
- UI Events
  - [SDK3 introduces a UI Event whitelist.](https://docs.vrchat.com/docs/ui-events) This means most UI menus will not properly work in SDK3. 


# Migration steps

[Video Guide](https://youtu.be/n3AuNJW2iAc)

***

- **Migrate your projects at your own risk! This system will permanently change your project that you cannot reverse!**
- **Please Follow Every Step In Order!**

***


1. [Update the project to Unity 2019](https://docs.vrchat.com/docs/migrating-from-2018-lts-to-2019-lts) and verify **In VRChat** that everything works properly.
1. Open an empty scene by clicking File/New Scene or by pressing Control + N.
1. Open the Project Settings window.
   - Go to the "Editor" tab, find "Asset Serialization" and change the "Mode" to "Force Text". Give it time to reserialize your project.
   - Keep the Project Settings window open.
1. Close Unity.
1. **Backup Your Project!** This is the last time it is known to work in SDK2.
1. Delete the "Assets/VRCSDK" folder.
   - Keep the "Assets/VRChat Examples" folder, as the prefabs included here are necessary.
1. Delete all other scripts that use VRChat components.
1. Delete Post Processing if it was manually imported and not through the package manager. 
   - VRCSDK3 will automatically download this when imported.
1. Open Unity.
1. In Project Settings, go to Player Settings, remove all Script Define Symbols and press enter, allowing Unity to recompile.
1. Resolve all compile errors shown in the console. 
   - Remove or fix all scripts looking for SDK2 components.
1. Import [VRCSDK3 (Udon)](https://vrchat.com/home/download)
1. Close and Restart Unity.
1. Resolve any remaining compile errors.
1. Import [CyanTrigger](https://cyanlaser.booth.pm/items/3194594)
1. Import [CyanTrigger SDK2 Migrator (Patreon)](https://www.patreon.com/posts/57051511)
   1. (Optional) Update the asset deny list to add folders that SHOULD NOT be migrated. 
       - "Assets/CyanTriggerSDK2Migrator/Resources/SDK2MigrationDenyList.txt"
   1. (Optional) Create the asset allow list file to limit migration to only files under specified paths.
       - "Assets/CyanTriggerSDK2Migrator/Resources/SDK2MigrationAllowList.txt"
1. **Backup Your Project!** If an error occurs, you will need to start over from this point before migrating again.
1. Find the menu item at "Window/CyanTrigger/Migrate SDK2 Project". When ready, and you have accepted the risks, click "Yes, Migrate Project".
1. Check the Unity Console window for migration information. **There will be warnings and errors!** 
   - Some errors are for information only, such as mentioning an action can't be converted. 
   - If you get an exception that breaks the migration, copy the error and send it in [CyanLaser's discord](https://discord.gg/MH8f8hCMcP) to help debug the process.
1. If no _major_ errors, open your world scene and verify **in VRChat** that everything works. 
   - Standard Asset scripts, UI events, and animation events currently will not convert and will not work in VRChat. 
