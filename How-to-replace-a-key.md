
***
## Remapping a key

Remapping a key needs two steps, apply changes to FRemapInputSettings, and replace mappings in all PlayerInput classes.
To apply the changes, ApplyChanges function from FRemapInputSettings will to the thing, passing an array of action changes and an array of axis changes.
Then, to replace mappings in all PlayerInput classes, there's two way to do it. First, the RebuildAllKeyBindings function from RemapperBlueprintFunctionLibrary will iterate through all PlayerInput classes, and will rebuild keymaps by itself.
But it's also possible to just get the PlayerInput class from a PlayerController, and call the ReplaceAndRebuildKeyBindings function to do the same thing.

That's the basics for remapping a key, but **don't forget to save** the new remap data somewhere, in a config file for example.

## Check for duplicates keys

Also, before calling ApplyChanges, it also possible to check if the user didn't input the same key for the same Action/Axis.
CheckForDuplicateInputs function will check, and return a FRemapErrorData array, containing all duplicates founded.
If the returned array is empty, then it does mean that no duplicates were found.

Functions are included to get duplicated Action/Axis, depending on the ErrorLayoutType :
* Action_Action, use GetActionActionData to retrieve the duplicated actions
* Axis_Axis, use GetAxisAxisData to retrieve the duplicated axises
* Action_Axis, use GetActionAxisData to retrieve the duplicated action and axis