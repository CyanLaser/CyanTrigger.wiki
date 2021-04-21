CyanTriggers have some unique actions compared to general Udon programs. At this time the list is short, but may grow over time.

# CyanTrigger.SendCustomEvent
This is CyanTrigger’s version of UdonBehaviour.SendCustomEvent. For other objects, this behaves exactly the same. When this is targeting itself, “This CyanTrigger” variable, it will optimize execution by jumping in assembly. In the future, this action may have more options, such as possibly having parameters, but this is not yet implemented.

![CustomEvent](https://i.imgur.com/iRnNlqQ.png)