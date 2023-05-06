This page is for changelogs for 0.4 versions. [Future version changelogs will be listed on the release page](https://github.com/CyanLaser/CyanTrigger/releases)

# Before Updating!
## v0.4.x (Unity Package)
When updating from v0.3 to v0.4, **Delete the CyanTrigger folder in your assets before importing!** This includes:
* `Assets/CyanTrigger`
* `Assets/CyanTriggerExamples`

## v0.4.x ([VCC](https://vcc.docs.vrchat.com/))
When updating from a Unity Package install of CyanTrigger to the VCC compatible version of CyanTrigger, **Delete the following folders from your project before importing the package**. VCC is intended to handle this automatically, but as of VCC version 1.0.1, it is currently broken and must be done manually.

* v0.3
   * `Assets/CyanTrigger`
   * `Assets/CyanTriggerExamples`

* v0.4 (If you never edited CyanTrigger settings or favorites, the entire `Assets/CyanTrigger` folder can be safely removed)
   * `Assets/CyanTrigger/DefaultCustomActions`
   * `Assets/CyanTrigger/Editor`
   * `Assets/CyanTrigger/Examples`
   * `Assets/CyanTrigger/Resources`
   * `Assets/CyanTrigger/Runtime`
   * `Assets/CyanTrigger/CyanTriggerLicense.txt`
   * `Assets/CyanTrigger/package.json`

Note that Examples and Default Custom Actions can be found under `Assets/Samples/CyanTrigger/0.4.2/`

When using Source Control, [be sure to exclude the CyanTrigger Package](https://vcc.docs.vrchat.com/vpm/source-control#exclude)

# Changelog

* [Future version changelogs will be listed on the release page](https://github.com/CyanLaser/CyanTrigger/releases)

# v0.4.2
* Fixed bug causing compile to fail if Auto Set Sync Mode was disabled

# v0.4.1
* Inspector
   * Added option to name CyanTrigger programs. These do not need to be unique
   * Added button at top of inspector to edit CyanTrigger comment
   * Added editors for types, allowing you to create them in the inspector: Char, SByte, UInt, UShort, ULong, Vector2Int, Vector3Int, Matrix4x4, Bounds, Rect, Ray, Plane
   * Using SendCustomEvent on a built in event will now show that event's parameters 
      * Ex: OnPlayerTriggerEnter now has the player as a parameter
   * Fixed the Debug "Execute" buttons in playmode to just execute actions. These can still error if the actions use event parameters.
   * Variables with the same name will now display a number in brackets [] in variable selection lists to allow selecting any rather than just the first defined
   * Custom Actions display its description in the inspector. 
      * All Default Custom Actions now have descriptions.
   * CyanTrigger footer is now 2 lines instead of 4
   * UdonBehaviour for CyanTrigger programs now has minimal information
   * Fixed CyanTrigger gizmo lines drawing to objects in prefabs not in the scene
   * Fixed some types not having a unique name. Ex nested enums
   * Fixed local variables allowing invalid characters in the names.
   * Fixed some inspector bugs that cause visual problems or render errors
* New Actions and Custom Actions
   * Added `UdonBehaviour.IsCyanTrigger` to check if an udon program is a CyanTrigger
   * Added `UdonBehaviour.GetCyanTriggerProgramName` to get program name for CyanTrigger. This will be null if not a CyanTrigger.
   * Added CustomActions for `GetCyanTriggerComponent`, with variants for multiple, get in children, and get in parents, and option based on program name. 
   * Added CustomActions for setting CyanTrigger programs enabled or toggle similar to GameObject.SetComponentActive. Has option for program name or all CyanTrigger
   * Added EnumToInt action to get int versions of any enum. Note there is no way to convert back from int to enum
   * Added CustomAction fixes for `Mathf.SmoothDamp` and `Vector3.SmoothDamp`
* Custom Actions
   * Added Utility button to CyanTrigger Editable Programs to auto create a custom action for that program with all events exposed, making it easier to create custom actions.
   * Custom Action editor now shows the variables in the list to help distinguish between actions with the same name but different inputs
* Compilation
   * Fixed InstanceOwner gate always working even for non instance owners due to VRChat bug
   * Fixed errors when creating a VERY large program (more than 512 variables or externs)
   * Fixed errors trying to call SendCustomEvent to a built in Udon event before that event was processed.
   * Throw compile error if SendCustomEvent to local method has wrong parameter names
* Updated all example scenes
   * Fixed missing reflection probe bake (auto bake lighting enabled)
   * Combat training dummy now has sprite in health bar and uses Image.set fillAmount instead of modifying the transform.
   * Updated Player Raycast Teleport to get the point vector in each path, and only set the object's transform once outside the if/else
   * Updated player voice examples to disable collider first to ensure late joining works.
   * Updated PlayerAudio example program to now work closer to SDK2's audio override
      * Global saves values, OnTriggerExit will set back to global or default if no global
   * Copied SyncedUI into the SyncExamples scene since it relates to sync
   * Updated Spawn Object and Object Pool examples to no longer have logic on the trashcans, but destroy/return logic is on the objects themselves. 
   * Added CyanTrigger on the ObjectPool example to auto set the object pool variable for all pooled objects.
* Other changes
   * Internal changes to better support the SDK2 Migrator
   * Properly apply certain changes to prefabs
   * Recompile CyanTriggerPrograms on import or in scene verify to ensure always valid
   * Fixed UdonBehaviour with CyanTrigger Program but no CyanTriggerAsset component not showing public variable editor
   * Fixed CyanTriggerAsset inspector resetting variables if program does not match program on UdonBehaviour
   * Fixed adding CyanTriggerAsset from UdonBehaviour not copying public variable data

# [v0.4.0](https://www.patreon.com/posts/cyantrigger-v0-4-68246897)

## CyanTrigger Icon
CyanTrigger now has an icon! Every CyanTrigger component will have this icon and it will show every CyanTrigger in the scene. Clicking on the icon will select that object. 

<br><img src="https://lh3.googleusercontent.com/pmy6uk_dphgSD6L9SYsapUHOu5-pnEMOy7MWd7ibAqjScH_w0fyHJ_T-3mWpP9Rl7V0W4AtmQASVFSN8TxdYAiGAw7vSdSMkf89bQUSPtxjHQbZcaeI_9GA3dwvtyVuBE0Q5b66KsiStxvaiwQ" alt="Icon in scene" width="50%" />

You can hide the icon in the Gizmos section
<br><img src="https://lh3.googleusercontent.com/XfM6OpON5Qe-0VhHMy5VX_1j89U40gvSUkCUu_rkyYhjaq0haYsMTdLtP4wmieE6J6wQI3sz_H8-SS_IJoRqpMp8x_Pb6KPQEV6KRFNL2X7salwj0APrsrvF8QF49ALlBDIEcN-acyjbQrmISg" alt="Icon gizmo toggle" width="50%" />

## Color Themes
The CyanTrigger interface now has color to help distinguish items. 
<br><img src="https://lh5.googleusercontent.com/MNh7gB7ufDrTJYaAImuSdqe6MPkhnwshNSOKjUXtrNOKL9Y_j2HZOv7__M9x5P4WT4I_4yxA3js_22e5VzV_65fXxywKahObIxPkIDf2elb2Ymzv8sCRMQVPmig9YMnkHP6aGiNL3iFOQ2vZtA" alt="CyanTrigger in color example" width="50%" />

All color options can be changed in the settings. Light and Dark themes can be configured separately. Colors can be exported and imported so people can share their themes. If you don’t like the color, you can also disable it to go back to the previous look.
<br><img src="https://lh4.googleusercontent.com/KYbchWCW_NKNzfRvycfARfXE46WtPByWcDdu2-fPKNvt2KJO_06yfNraBGVREAWWKaztB30HTPjAOY2vkOuczhqAvBsr6xWSYcdUifR6_QcKakQbyShNzsDmGJsI1wpjtnOnqWiQEqAkcRt8Rg" alt="Color Theme Settings" width="50%" />

## Event Replay
CyanTrigger now has an option for replaying events for late joiners. This is my replacement for a simple method of syncing similar SDK2’s Buffered Triggers. Note that while similar, these are NOT the same and will act differently. A video tutorial on this will be released along with V0.4. You can also read [the documentation](https://github.com/CyanLaser/CyanTrigger/wiki/Networking#Event-Replay) now to get the general idea. There are 3 Replay Types: Replay Once, Replay Parity, and Replay All. Along with these options, there is a new Action called Clear Replay which allows you to clear replay data for an event.
<br><img src="https://lh3.googleusercontent.com/0L_M7DNcJPuSfJr6r4j7tTt_m5zrbtmz05jERMdYX6IkLQxmVy02k55itVCAGceOX2usnYE9miozt-0yBV0G9Uam3LKNgOFNY_p_miPPPno9yn-NaEwP5Nf8dkFkXxqgr_Mt9tosRpYRDprryQ" alt="Event Replay Example" width="50%" />

## Option Selectors
Some actions now have dropdown selectors allowing you to pick specific items instead of manually typing it out and potentially making a mistake.
<br><img src="https://lh3.googleusercontent.com/aPzecWAzml55xHu1jeQovV2B_Auhxo0v1s6qEmGBjd6C9Z3Lu7FGcmGPdTpCCerSjLW1FVvel0CbfDwHJrT4o7CTDXeFuTnQjkctgXbk18DuTWccuuBNbQN10f31HWLrWFHU0rjdtWyuEOz3dQ" alt="Option selector example" width="50%" />

* UdonBehaviour.SendCustomEvent
* UdonBehaviour.SendCustomEventDelayedFrames
* UdonBehaviour.SendCustomEventDelayedSeconds
* UdonBehaviour.SendCustomNetworkEvent
* UdonBehaviour.SetProgramVariable
* UdonBehaviour.GetProgramVariable
* UdonBehaviour.GetProgramVariableType
* All Animator.Set Parameter actions and Custom Actions
* GameObject.SetComponentActive

## Custom Event Parameters
You can now define parameters on Custom Events, making it easier to pass data around between CyanTrigger events, including different CyanTriggers. When using UdonBehaviour.SendCustomEvent, events with parameters will show and provide editors for each parameter. You can only use parameters with local events that do not have a delay. Note that this only supports CyanTrigger and not UdonSharp methods.
<br><img src="https://lh5.googleusercontent.com/Z8Hpn--s8u-6JU3NXriT1D0NOzGrscL17nqFwDgHaEMcwbdBFV0vHk11Swfu09ZbQLXHFf-StJjXrAXipLltqiiQUiadwpbPmsuHXhx8phIua_3PPAVwQ2TEN1MjeoExamDt5Grrj9sXKUwtAQ" alt="Event Parameters" width="50%" />
<br><img src="https://lh3.googleusercontent.com/LhRpLVNg9LMjnY-_Uat9VOJSYj03WRS7IALwhpOtB1iqfQhkgCuPc5xpcrSn_pzGUZureXnAo8RTWLyUnNHMerT5j-SqGM_IL9_b0yA1hhvU-WHL_CATo81mp55EpnuJ-GrwsmFm-HmK1Dvuhw" alt="Event Parameters use" width="50%" />

## CyanTrigger In Playmode
You can now view CyanTrigger in playmode! Along with viewing all events, actions, and inputs, the variable editors will edit the current values for the UdonBehaviour. You can also execute specific events by clicking the buttons above the event.
<br><img src="https://lh5.googleusercontent.com/Vi06BRI-ulY7FNAVXTUNIrstmvIKL4PvcCxFzgSZ8e3_OPZtVew0TraQ2xpcXmcsOwtFBUXaUlhOkKCOVZoyEm5QHrV10zsXAYwcujktmQ6vz-94Fb4OT-ZtkMu7P39rvQmhhp32b852rtsjxA" alt="CyanTrigger in playmode example" width="50%" />

## Documentation Buttons
The CyanTrigger interface now has many buttons to let you bring up the documentation for a part of the interface. All buttons for the interface will take you to the [CyanTrigger Wiki](https://github.com/CyanLaser/CyanTrigger/wiki/). If you hover over Actions, Events, and Variables the documentation button will also appear here so you can read the Unity or C# documentation on that Action, Event, or Variable Type.
<br><img src="https://lh4.googleusercontent.com/EqwQF9yUVX-D85iwJreqdXOvMjK137E6FEMhwBoENAo9wLp2oRyP7NDOoYPh7vWwd4CRru8iFssEVz-eu932MfeKhs_vfxpAEnMG-k6IFt5IkPFXMhuGh4DdvESjpz6kLO1uabHd1zQimoICyA" alt="Documentation labels" width="50%" />

## CyanTrigger Program Asset
You can now create CyanTrigger Program Assets similar to UdonGraph and UdonSharp. These assets contain all the logic for a CyanTrigger, can be edited at any time outside the scene, and can be reused on multiple objects or even the same object. Since it is a file in the Assets folder, it can be exported and shared between projects. CyanTrigger components and Program Assets can easily be converted between each other, so you aren’t locked into just one. You can read more information on [the documentation](https://github.com/CyanLaser/CyanTrigger/wiki/CyanTrigger-Program-Asset).
<br><img src="https://lh4.googleusercontent.com/74pXBHTR95UYfXO7U1xjQax5MAmPmOyBBosCL_PQz7JPdQZiOBQMxOcvzf1BeWCzDl_6ohFGSkzozgAX69tfU5HsZXxT9yc5MJrTVLygTfs_HVw6Sn5HLX6upGdGal8Cz_hFzS8uhtpYP3j35Q" alt="Create CyanTriggerProgram" width="50%" />

Along with the new Program Asset, there is a new Component called “CyanTriggerAsset” which is the intended way to use a Program Asset in a scene or prefab. This new component lets you edit the program asset in the scene inspector, saves variables, supports multi object editing, and properly saves prefab and nested prefab changes!
<br><img src="https://lh6.googleusercontent.com/iV-BjZFm9DxfWgwOgAQDkjpUekVsbAeX4Phh3H8obqjmYO_Sdb9MlmvtwmqKkGGMPp9QcsiW4WBW90a0u-J3p88iQzVwBxPPWtvKxmLKExITalvY82Dg6zAV38jjs3rEOYFstXTZ4HWE39FkOw" alt="CyanTriggerAsset component" width="50%" />
<br><img src="https://lh3.googleusercontent.com/YaKI4gZO9rU29pk8W40023ZIXaU7dJfMVq-ErLL2fn4l2697HrDCKtHAA4sZPWKlj5nyWblpmpyvIazgo7sOQUXjC5BFngZ4FuyEJxlfyFKqkKDnaD-hCknmK57JtRFgQC7SelnBXyrmOx1wvQ" alt="CyanTriggerProgram" width="50%" />

## Custom Actions
<br><img src="https://lh6.googleusercontent.com/LBG0HxRf7i0f4aBhxfGXYJHvtHePXos5xnrehyHPSSntKR0nh_MYwZWPdSpY2FnoKJn21OXaRp5dNtVf1YvDIw1lPK6hRZ0EEuyRRE2iVhi6KJOA7e50eHM4BjZkJjOnuVoq2SKO3MDbgUqA4g" alt="CustomAction Icon"/>

Custom Actions are CyanTrigger’s implementation of “Sub Programs”. These have existed since the first version of CyanTrigger, but had many limitations… But not any more! All known bugs have been fixed and multiple new features have been added, expanding the power of Custom Actions. With the Custom Actions framework, you can define your own Actions, Events, and even custom variable types. Custom Actions can be as simple as a shortcut to writing a few actions you use often, to as complex as full custom programs that are automatically added to a CyanTrigger that references it. Be sure to check out [the documentation](https://github.com/CyanLaser/CyanTrigger/wiki/Custom-Actions) to learn more about them and how to create them.

Here are some of the features with Custom Actions:

* Define your own Events, Actions and Variable Types using CyanTrigger, UdonGraph, or UdonSharp!
* Supports Auto-Adding Events and Actions
* Supports networked events, delayed events, synced variables, and variable changed events
* Supports “Instances” allowing you to use Custom Actions with different data on the same CyanTrigger

When using Custom Actions in a CyanTrigger, there are more indicators letting you know something is a Custom Action. Custom Actions will now have an asterisk* after the name, display with a different color in the Action List, and when expanded, will show the program and definition allowing you to click into it to see what it is doing. When you hover over a Custom Action, instead of a documentation button, you will see an icon you can click to also go to the program that defines it.
<br><img src="https://lh4.googleusercontent.com/ipg7M6nOLwdMcyNncsiQ9uV7gITKJwVpwzVNdVNEXRJChQtzaf3RL7pSuynhabX5yoANL2n3k3HccOhlqEmJfdJlj5LY5eXAnc2Tp1t4LsxKMcTjsZnBFN-44gRL6xlH6mE2eX5v6SlNdzLy_w" alt="CustomAction example" width="50%" />

## CyanTrigger Settings
CyanTrigger Settings have been moved into the Project Settings window. Along with the new location, you will see it separated out. At the top level, you can change settings, and under that you can select and change individual Variable, Action, and Event favorite lists. There is now a button at the bottom of every CyanTrigger that can open the settings window. Here are the settings options:

* Actions section
   * Compile All Scene CyanTrigger
   * Compile All CyanTrigger Assets
   * Clear Serialized Data
* Settings for when items should compile
   * Scene CyanTrigger: On Save, On Play, On Build
   * Asset CyanTrigger: On Build, On Edit, On Close
* UI Settings
   * Show Action Inputs
   * Use Color Theme
   * Editors for Dark and Light theme

<br><img src="https://lh3.googleusercontent.com/PbPM1oVE1EsJjLoTNUR82hP5qyQK6LF_Rf1KlsnnLYOWh_QIdHVdgyBoPx3m0rzHXdys12HBQ_7C-uUB9ipRuSBlJ7q23kS2ImPskg-x9EHibHgaGAhv78XSF6VTryOGLy7skNo43q8VHWyT3w" alt="Settings preview" width="50%" />

## Event Warnings
Some Events in Udon seem to act global even when the CyanTrigger broadcast is set to local. For these actions, a warning will appear to let you know that something may be strange, and suggest using one of the available Custom Actions to help limit it. These warnings will show in the inspector and log during compile time, to help warn about CyanTrigger created from before v0.4. If an Event is intended, the warnings can also be ignored for that CyanTrigger.
<br><img src="https://lh4.googleusercontent.com/SsXDtnBz678BHWxLlmU-K1Aiw0vEcSEc41TxJO2bBK_2wSKZ5waL-QBPrSXhAfd7H2nADvswStkIgS6dfIfJ96PmPQRsM0GRoyQeEf5imZU8LbgbdKUlezO1P355HdPbO2_SbozCJlDs07nR2g" alt="Event warning example" width="50%" />

## Auto Determine Sync Mode
Figuring out Sync in Udon is difficult and can be confusing for new users. With this new setting, CyanTrigger will try to auto figure out the “Sync Mode” for you. It can also be disabled so you can set a specific Sync Mode. With this, Sync Mode None is now supported with CyanTrigger.
<br><img src="https://lh6.googleusercontent.com/oHg9XXz-kMwZ7YzcooL4wZ5To8-SAGdIdSUfsWX460cDNLThc6DJeyB5YBGabGMIkQPPZOTq7vOelhcpnzBRy-oo0dH2VlBClFHBOK8WAgoKAsF3k28lUPiuiuc-foIwY-ds-GDfEscwX0TKSA" alt="Auto syncmode example" width="50%" />

## In-Line Output Variables
In the previous version, when an action modified a value, the variable had to be defined in another action before an action used it. With V0.4, you can define a new variable on that action directly. This almost removes the need for a dedicated action to create local variables and will cut out a large number of actions for more complicated logic.
<br><img src="https://lh5.googleusercontent.com/MhFzCvUFtA4atFipmddBbi5uJ9JYvIYGY-lwQr_Ei5tecwAcMydjMdbXUInS3wHHSZmt05U6R0pVwyc53TS37ROVdan4ylJoMo-imGX8V_2ryOHrNul3Gi1LVlAUVg1UfNwaqyJMZtc_ZP0ocg" alt="In-Line variable example" width="50%" />

## Variable Groups and Comments
The Variables section now supports groups and comments, helping you organize your variables. If working with CyanTrigger Program Assets, variables can also be hidden to not distract from the main inputs.
<br><img src="https://lh6.googleusercontent.com/M_fNlo20mTYNxMgbSEwuXjOvMz5Vd-Q9QiuaNd9P9jukz09-leZoY7dhrcwfpAZUnxU6vDsNCR-RVtMqIErK2KgnM0t0IRVFV8biK_k3H8IFqhLPLfGDYCEY2kn3a-0LDVxkJAUcCo3rDjp1rw" alt="Variable Groups and Comments Example" width="50%" />

## New Examples
More examples have been added and have been separated out in groups

* General Examples
* Player API Examples
* Pickup Examples
* UI Menu Examples
* Variable Examples
* Sync Examples
* Combat Examples
* AI Examples

You can find all under in your Assets folder under CyanTrigger/Examples/Scenes. Be sure to check out the prefabs too.

## New Actions and Events
If you want to read about all the Actions and Events that are specific to CyanTrigger and not in general Udon, check out [the documentation page](https://github.com/CyanLaser/CyanTrigger/wiki/CyanTrigger-Events-and-Actions).

### OnTimer
SDK2’s OnTimer is back. You can easily create cancel-able delays again.
<br><img src="https://lh6.googleusercontent.com/lFHcikc-WuGOvjvymbePt0WXv-5PNeeWdEV085ijDJ6MfiSOcz5KcE5bOCu1PdAVHWh0lx9yKMJcuyQNkdBiyDhz-7k8KZjXl0TH_5ZYsF0cY7FJKcaH4qzA9aZwJrv55R437mf16W2LczC6RA" alt="OnTimer Example" width="50%" />

### GameObject.SetComponentActiveToggle
GameObject.SetComponentActive already existed, but the toggle version was missing. Not anymore. Now you can toggle components more easily. This action also supports dropdowns to select the component without typing it manually.
<br><img src="https://lh3.googleusercontent.com/W4uJK7bx_cYzxrWn-22vXx9qs5xT_dyqkk08A5ZAkKUGWfn97Q76p8rQGO32BWh1_TWaZg_ySbn36NF6NJxovClycBdIXNxFm-A-x7RBJkrZmdr8gmStrMusQDxZLjX4b5rZcwd61Jl_bDin8w" alt="SetComponentActiveToggle Example" width="50%" />

### ForEach
The For action already existed as a way to easily loop between two values. With ForEach, you can now easily go through each element in an array, saving a few actions to find the length and get the object from the array.
<br><img src="https://lh4.googleusercontent.com/YlfCl2wbZeUjQ3JSSnJJ3ztCU3s0qs5FgU2uS5fiX2z9hvgBiQnIhCvEGFcZsovmweNLOyx6grXth-k48ydvogEFnqcqn4IYUTc9wnQzSfoMOV_GhFxH_TRfYN7PMRMhCUDog22HQfqjkhqFGg" alt="ForEach example" width="50%" />

## New Custom Actions
Multiple Custom Actions have been added to help in creating logic. Since they use Custom Actions, it means you can look at how they were created, if you wanted to learn or make something similar.

### UdonBehaviour.RandomEvent
One major lacking item in CyanTrigger compared to SDK2 was that randomizing events was very tedious. It took over 14 actions just to pick between 3 events. That’s not usable at all. With the UdonBehaviour.RandomEvent Custom Action, it’s all in one to easily randomize between any number of events!
<br><img src="https://lh3.googleusercontent.com/ffV3w7YVr2fR4JzwtrM4c5J8LuOMdbu8Ydda8W7nZbl22WaDiPS90iBDy6v52cXkLPXn5eTvOl9m-yAcASG0wRmhUkkfmn5200evAQdIpiaB_P3lacvVgWiTeu6K6jaNvHc3J-N7Go78ZfjNBg" alt="Random Event Example" width="50%" />

### OnKey Events
Another event from SDK2 that was missing in CyanTrigger was OnKeyDown and OnKeyUp. While it was only about 4 actions, these have now been simplified into one Custom Action selectable in the Event List. You can now easily check for keys on your keyboard again.
<br><img src="https://lh3.googleusercontent.com/qfMJwkZswoIzot7AjR4x4ZoqG0uc_knqsilPdT3i-k9DuOwGbLwmwIFgjrdIjzPabwFozn7GZEPw3z3Egu6ZV-GbO404Bl2OLN5DTyHjnH4e13_oiVnAJTlCw_BJR3LGegnmJk2H9laXU_AocQ" alt="OnKey Example" width="50%" />

### DataCache
DataCache is a new collection of Custom Actions to help reduce the need for finding specific objects and getting/setting values on them. These actions allow you to set a key value pair, and then get the value on ANY other CyanTrigger using that key. There are multiple supported types for DataCache, and since string is supported, you can also expand it to make your own. DataCache is extremely helpful when working with Udon Singletons and prefabs. If you have a prefab that you don’t want to manually link up a GameObject or UdonBehaviour, you can use DataCache to set it once, and have everything just get it. The prefab now becomes drag and drop! An example of this is used in the new FadeController prefab with the associated Custom Actions. DataCache uses VRCPlayerApi tags behind the scenes.
<br><img src="https://lh3.googleusercontent.com/dHhP6mMwkZ43fY9g_LZwPtGAeT00mo6u8aeYuUdoPbFiOXIaGBARF019fPEr4DuA-COqK_yWpCtKE2qhL-GxNU-nVmptXW16xvPWjCqdOQ99n4M1nkKcNzgykvxMQbhlu1L2Cd5e4Yg7VeS5Zg" alt="DataCache Example" width="50%" />

### ArrayLists
Udon does not currently support the List type, which are auto growing arrays. With Custom Actions and the new Custom Action Instances, you can create your own lists or use ArrayList instead to auto handle your array size. Pairing UdonArrayLists with UdonDataCache is an easy way to have one object keep track of many others for sending events.
<br><img src="https://lh6.googleusercontent.com/JAwx1iXp7RQhLCUi3cIOK6KatHUyITjUSsGWUYvrNfn16mDe5sTHgrIYR7JOTF0ziurVJxLYYlLglm_kEtIzgKyUR10foc8JZW4xNpCZcvCrdQJvs9OvQEMtVv_qTHOCPXYRDf5unIuakzxtLg" alt="ArrayList Example" width="50%" />

### Other Actions and Events
There are too many actions to fully describe, so here is a list.

* Transform.Respawn
   * Save the initial position and allow you to respawn it at any time.
* Intended for unsynced objects
* Transform.GetLocalPositionAndRotation
* Transform.SetLocalPositionAndRotation
* Transform.GetPositionAndRotation
* VRCPlayerApi.TeleportToSeamless
   * Teleport relative to an object. Can be used to hide that the player was even teleported
* VRCPlayerApi.TeleportToRandomArea
   * Teleport to a random point within an area so all players don’t end up on top of each other.
* VRCPlayerApi.GetPositionAndRotation
* VRCPlayerApi.GetTrackingPositionAndRotation
* VRCPlayerApi.GetBonePositionAndRotation
* OnPlayerCollision Enter, Stay, Exit with Local and Remote options
* InputUse, InputGrab, InputDrop, InputJump with Value and ValueHand options
   * Checking for each input type what the value is (up or down) and on what hand.

## Important Change - CyanTrigger.SendCustomEvent removed
The action CyanTrigger.SendCustomEvent has been removed, and will ***automatically*** be replaced with UdonBehaviour.SendCustomEvent. From now on, use this new SendCustomEvent instead, as it works for all Udon types and is not limited to just CyanTrigger.

## Important Change - Before Importing
Since this is a major update, in order to upgrade from a previous version of CyanTrigger, **you need to delete the old CyanTrigger files first before importing**. This includes the CyanTrigger examples folder. Any scripts that referenced CyanTrigger will also break and need to be manually updated. This means that the SDK2 Migrator does not support this version. An update will be published later to resolve this.

##Other Changes
* Significant optimizations to CyanTrigger initialization
   * 6 to 10 seconds removed on every enter playmode and assembly reload.
* General improvements to CyanTrigger Editor performance
* Support for Disabled Domain Reloading to enter playmode instantly
   * Must use ClientSim as CyanEmu does not support this.
* All CyanTrigger files moved under one folder
   * Support for moving the install path without breaking things
* Global Variable and Event names can now support foreign characters
* Local Player variable will never be null
* Assembly generation optimizations
   * CyanTrigger will only have the start event if it actually uses it
* Fixed Variable duplicate name check to actually increment the number instead of always append 1.
* Other Settings, Sync Settings, and Variable Settings will save toggled state in the UI
* Event comments now render above the event and display when collapsed.
* Added null variable option to get rid of orange box if you explicitly want null
* Improved Drag and Drop when working with different nesting levels
* Fixed a few bugs breaking the Inspector when moving, deleting, or undoing events
* Fixed changing events not properly clearing out used event variables
* Fixed undo when adding CyanTrigger to a GameObject
* Fixed CyanTrigger with removed Udon on prefabs
* Better prefab support for Variables, Events, and Action editors
* Pressing enter + control, alt, or shift with an action selected will edit the comment on this action or finish editing the comment.
* Condition bool, For index, ForEach index and value can now all take existing variables or create new.
   * This means If condition can now check a variable directly instead of needing to set the value.
* Many other changes…
