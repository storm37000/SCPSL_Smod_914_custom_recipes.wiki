Welcome to the SCPSL_Smod_914_custom_recipes wiki!

Adding in ANY config line overrides all the vanilla recipes for that item and knob setting and will replace it with the ones given by you.
Don't know what to change or what the default recipes are? Look for the `914.txt` in the same folder as your scpsl.exe ! (A round MUST have started at least once for the file to generate.)
**EVERYTHING IS CASE SENSITIVE**
-
=============Config Options Example=============
```
CHAOS_INSURGENCY_DEVICE__ROUGH: -1
CHAOS_INSURGENCY_DEVICE__COARSE: -1
CHAOS_INSURGENCY_DEVICE__ONE_TO_ONE: CHAOS_INSURGENCY_DEVICE
CHAOS_INSURGENCY_DEVICE__FINE: CHAOS_INSURGENCY_DEVICE
CHAOS_INSURGENCY_DEVICE__VERY_FINE: CHAOS_INSURGENCY_DEVICE
```
The config entries allow for multiple items so you can have a comma separated list of items and can even mix numeric IDs and names.
For example `SENIOR_GUARD_KEYCARD__VERY_FINE: MTF_LIEUTENANT_KEYCARD,-1` will make a 50-50 chance for very fine to turn a senior guard keycard into a MTF lieutenant card or destroy it(-1 means destroy).
-
the item name and the Knob setting name are separated by 2 underscores ( __ ).
After the :  you can use either a numeric itemID or an item name (refer to 914.txt).
List of itemIDs are in the #resources channel on the SMOD discord or a list of item names are in your `914.txt`.
-
=============List of Knob setting names=============
```
ROUGH
COARSE
ONE_TO_ONE
FINE
VERY_FINE
```