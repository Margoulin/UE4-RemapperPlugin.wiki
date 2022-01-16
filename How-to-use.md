## Generate custom mappings

To use the function GenerateMappings from RemapperBlueprintFunctionLibrary, it will needs first FRemapInputSettings structure with it's RemapData filled with changes made by the user. The function will by itself load project Input mappings, and with apply remap data to it. Then after the function call, FRemapInputSettings's action mappings and axis mappings can be used by PlayerInput classes.

Before calling GenerateMappings, it's possible to use the CheckRemappingsData. It will loop through all remap data and check if something's wrong, for example a non-existing key or a non existing Action/Axis name.

## Initialize PlayerInput with custom mappings

Then the easiest way to use new mappings, it's to replace PlayerInput data from the PlayerController, using ReplaceActions and ReplaceAxises functions. We also have ForceRebuildKeymaps function, we don't need to call it during BeginPlay, because PlayerInput will first build keymaps during the first Tick call.