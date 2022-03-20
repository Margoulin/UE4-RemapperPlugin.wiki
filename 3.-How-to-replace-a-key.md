
***
## Remapping a key

Remapping a key needs two steps, apply changes to _FRemapInputSettings_, and replace mappings in all _PlayerInput_ classes.
To apply the changes, _ApplyChanges_ function from _FRemapInputSettings_ will to the thing, passing an array of action changes and an array of axis changes.
Then, to replace mappings in all _PlayerInput_ classes, there's two way to do it. First, the _RebuildAllKeyBindings_ function from _RemapperBlueprintFunctionLibrary_ will iterate through all _PlayerInput_ classes, and will rebuild keymaps by itself.
But it's also possible to just get the _PlayerInput_ class from a _PlayerController_, and call the _ReplaceAndRebuildKeyBindings_ function to do the same thing.

That's the basics for remapping a key, but **don't forget to save** the new remap data somewhere, in a config file for example.

## Check for duplicates keys

Also, before calling _ApplyChanges_, it also possible to check if the user didn't input the same key for the same Action/Axis.
_CheckForDuplicateInputs_ function will check, and return a _FRemapErrorData_ array, containing all duplicates founded.
It requires an KeyConfiguration Datatable (see the datatable page as reference) as a parameter, to check on layer settings.
If the returned array is empty, then it does mean that no duplicates were found.

Functions are included to get duplicated Action/Axis, depending on the _ErrorLayoutType_ :
* _Action_Action_, use _GetActionActionData_ to retrieve the duplicated actions
* _Axis_Axis_, use _GetAxisAxisData_ to retrieve the duplicated axises
* _Action_Axis_, use _GetActionAxisData_ to retrieve the duplicated action and axis