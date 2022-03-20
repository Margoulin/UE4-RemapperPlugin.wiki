## Used in logic

### InputName

Represent the Action/Axis input name in the project settings.

### Layer

Specify or not if this input is on another layer.
For example, in a third person shooter, depending on your character aiming down or not, pressing the right trigger will result in different actions.
Aiming->Shoot, Not aiming->melee  By specifying a different layer for those actions, you can avoid _CheckDuplicate_ function to report having the same key assigned to those actions.

### EntryType
	
Determine the type of the input. If the input is an action, then set it to _Action_. If it's an axis with a positive scale, set it to _Axis_Pos_. Otherwise set it to _Axis_Neg_.

## UI Only

### Name

Purely for UI use, to display for example the name of the action/axis in the settings
	
### bCanEditKeyboard

Purely for UI use, means to allow or not the user to edit the keyboard key

### bCanEditGamepad

Purely for UI use, means to allow or not the user to edit the Controller key

### AssociatedRow

This one is quite special, it's only for cases where controller and mouse/keyboard uses different Action/Axis. When it's not empty and filled with a another row name from the same table, it's possible to gather both rows and display them as one.