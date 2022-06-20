## Main Objective Configuration Parameters:
### `"ConfigVersion"`
Integer.

> Current config file verstion. NEVER CHANGE THIS!

### `"ID"`
Integer.

Unique objective ID.
Make sure this ID is different for every single objective in this objective category!
You can use the same ID for a different objective configuration in a different objective category but never use the same ID in the same category twice!

### `"ObjectiveType"`
Integer.

Objective Type of this objective configuration.
As every objective type uses and handles different parameters and values we need to tell the system what kind of objective this is.
Always needs to be the category where the config file is located.
```
TARGET = 2
TRAVEL = 3
COLLECT = 4
DELIVERY = 5
TREASUREHUNT = 6
AIPATROL = 7
AICAMP = 8
AIVIP = 9
ACTION = 10
```

### `"ObjectiveText"`
String.

Objective text that will get displayed in the quest-log and quest hud when the objective is active and displayed.

### `"TimeLimit"`
Integer.

Time limit in seconds the quest player/s has/have to complete this objective.
This should be set and added in the quest configuration file that will contain this objective in its objectives array as it allows you
to reuse this objective in other quests with different time limit values or without one.

***
## Collection Objective Configuration Parameters:

Example:
```json
{
    "ConfigVersion": 1,
    "ID": 1,
    "ObjectiveType": 4,
    "ObjectiveText": "Collect a Survivor Dogtag",
    "TimeLimit": -1,
    "Collection": {
        "Amount": 1,
        "ClassName": "Dogtag_Survivor"
    }
}
```
***