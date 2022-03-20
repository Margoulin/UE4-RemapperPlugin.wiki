## Generate custom mappings

To use the function _GenerateMappings_ from _RemapperBlueprintFunctionLibrary_, it will needs first _FRemapInputSettings_ structure with it's RemapData filled with changes made by the user. The function will by itself load project Input mappings, and with apply remap data to it. Then after the function call, FRemapInputSettings's action mappings and axis mappings can be used by _PlayerInput_ classes.

Before calling _GenerateMappings_, it's possible to use the _CheckRemappingsData_. It will loop through all remap data and check if something's wrong, for example a non-existing key or a non existing Action/Axis name.

## Initialize PlayerInput with custom mappings

Then the easiest way to use new mappings, it's to replace _PlayerInput_ data from the _PlayerController_, using _ReplaceActions_ and _ReplaceAxises_ functions. We also have _ForceRebuildKeymaps_ function, we don't need to call it during _BeginPlay_, because _PlayerInput_ will first build keymaps during the first _Tick_ call.

## Profiles

With a _FActionRemapData_ array and a _FAxisRemapData_ array, it's possible to create a _FRemapProfile_ structure, and then save it in a Config file, in a Savefile, etc....
By just using the _FRemapInputSettings_ 's _ApplyProfile_ node, the profile data will be loaded, all mappings will be re-generated. Then we just have to replace _PlayerInput_ mappings (see Initialize PlayerInput with custom mappings)