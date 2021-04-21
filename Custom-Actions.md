CyanTriggers has a feature that allows for creating Custom Actions. At this time, this is still in development and some features that are missing. See the [Limitations](Custom-Actions#Limitations) and [Notes](Custom-Actions#Notes) sections for more details. Currently Custom Actions can only be made from existing Udon programs. You can use UdonGraph or UdonSharp and not CyanTriggers. All Custom Actions that come with CyanTriggers were made in UdonGraph. If you would like to study how they were made, you can find them under the “Assets/CyanTrigger/Resources/DefaultCustomActions” folder.

# Creating a Custom Action
You can create Custom Actions for both Events and Actions. If the Event is based on CustomEvent, then it will show up in the Actions list. If the Event is based on any other event, it will show up in the Events list. When creating Event Custom Actions, you must have at least one SendCustomEvent node with no inputs in your flow. This node will be replaced with CyanTrigger actions. 

It is best to have the Udon program created and finalized before creating the CyanTrigger Custom Action definition. When you have it ready, you can create a new Custom Action Definition by right clicking in your assets folder and selecting “Create/VRChat/CyanTrigger/CyanTrigger Custom Udon Action”. This will create a new Udon based Custom Action. Drag your Udon Program into the property and it will allow you to edit the definition. 

## Defining Actions
To begin defining Custom Actions from your Udon program, hit the plus sign in the “Actions” list. This will pop up a list of all Events in the Udon Program. You may create multiple Custom Actions from the same event. This is useful when you want to use default variable options that are hidden in the CyanTrigger interface. 

Once you have added an Action, choose a Namespace for your action. The Namespace will be used to determine where this action shows up in the Action and Event lists. If multiple use the same namespace, they will show up together. Similarly, also choose an action Variant name. This is equivalent to a method name and should describe what this Custom Action does.

## Defining Action Inputs
With an Action defined, you can also edit the Inputs into this Custom Action. The Variables list will show the inputs into this action. You can only use a variable once. The choices for variables are the Public variables in the Udon Program. Each variable has a few settings:
* Udon Name - This is the name of the variable in the Udon Program. Do not change the variable in the udon program as it will break this link.
* Display Name - This is the name that will show in the CyanTrigger interface. It can be whatever you want, but pick something descriptive.
* Description - Description of this variable. This will show as a tooltip over the displayname for the input in the CyanTrigger interface
* Repeat for Multiple Objects - This option is only available to the first input in the list. If enabled, the CyanTrigger inspector will create a list for the input. This action will then be executed for each input in this list. 
* Hidden in Inspector - This option is only available for constant values with a default value set. Using this you can create different preset variants of your action.
* Allows Constants - This option will allow constant values in the CyanTrigger interface. Not every type has an editor for constants though.
* Allow Variable Inputs - This option will allow variables to be used as inputs into this Custom Action. 
* Modifies Variable - If checked, this means that the Udon Program will modify the variable. If this is checked, then any changes to the variable in the Udon Program will be copied over to the input variable provided in the interface. If the user provides a variable with an OnValueChanged callback, that will be checked after the Custom Action has fully completed. If this value is not checked and the Udon Program modifies the variable, this does nothing to the variable provided in the CyanTrigger interface.
* Default Value - This is the value that will be defaulted the input allows for constant values. 

## Limitations
The Custom Action system is still early in development. There are limitations to what kinds of programs you can create. These may change in the future.
- Only one state - All instances of a Custom Action on a CyanTrigger will use the same variables. If it is not set in the inspector, it will be whatever was used last. This means that if you have a Custom Action that increments a variable, that variable will be the same for all uses of the Custom Action on that CyanTrigger. There is no way to have a unique variable for each use of the Custom Action, yet.
- One Event - As of right now, there is only one entry into a Custom Action. If you need something as a dependency, then it needs to be defined as another Custom Action and added in the CyanTrigger manually. 

## Notes
- While you can have multiple Actions defined in the same Udon Program and Custom Action Definition, it is best to keep it one action per Udon Program. This is because the entire Udon assembly for the Udon Program will be copied into the CyanTrigger and unused items will bloat the CyanTrigger program.
- **Do not duplicate** CyanTrigger Custom Action Definition files. Each defined action within them has a unique GUID to represent them. Duplicating the definition file does not properly generate new GUIDS yet. 
- Once you have defined a custom action, **do not change names** within your program source. Changing the name of the Custom Event, changing to another event, changing the name of a public variable will not properly update the definition and will cause things to break. You may however update the nodes within the program. 

## Examples
![ActionExample](https://i.imgur.com/rbr8VJR.png)

This is the Custom Action for GameObject.ToggleActive. The UdonGraph on the left uses Custom Event and has two public variables. On the right, you can see the CyanTrigger Custom Action Definition. There is only one defined action. This action only uses one of the public variables as input. This variable is allowed to be repeated for multiple instances of the action and it can be a constant or variable type. The variable will not be modified.

![EventExample](https://i.imgur.com/oB2sE0z.png)

This is the Custom Action for OnTriggerEnter.GameObject. The UdonGraph on the left uses the OnTriggerEnter Event and has one public variable. Note that the last node in the flow chain is SendCustomEvent with no inputs. This is important for Event Custom Actions as that is when CyanTrigger actions will be executed. You can have additional nodes following this node if you would like to perform more logic after all Actions have executed. On the right, you can see the CyanTrigger Custom Action Definition. There is only one defined action. This action uses the one public variable as input. This variable is allowed to be repeated for multiple instances of the action and it can be a constant or variable type. The variable will not be modified.
