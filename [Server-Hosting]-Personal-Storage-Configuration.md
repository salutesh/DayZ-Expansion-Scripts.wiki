[Return to the summary](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/Expansion-Personal-Storage/)

***
You can name a personal storage configuration file to what ever you want as long as it has the .json file extention and is placed in the mpmissions\MISSIONNAME.MAPNAME\expansion\personalstorage folder it will get loaded by the personal storage system.

## Configuration Parameters:
### `"ConfigVersion"`
Integer.

Current config file version. 
NEVER CHANGE THIS UNLESS YOU KNOW WHAT YOU ARE DOING!

### `"StorageID"`
Integer.

Unique storage ID for this personal storage.
Never use the same ID twice unless you want that multiple storages can display the same content.

### `"ClassName"`
String.

Class name of the object that will be used to spawn the personal storage object.
Need to inherit from "ExpansionPersonalStorageBase".

### `"DisplayName"`
String.

Display name that will be used in the personal storage menu or when the name-tags mod loaded and enabled next to the personal stroage mod.

### `"DisplayIcon"`
String.

Display icon that will be used in the personal storage menu or when the name-tags mod loaded and enabled next to the personal stroage mod.
Can be a ExpansionIcon or any valid image path.

### `"Position"`
Vector.

World position where the personal storage will be created at.

### `"Orientation"`
Vector.

World orientation where the personal storage will be facing at.

### `"NeedUnlock"`
Bolean.

If this personal storage need to be unlocked thrue one of the following conditions then set this to 1.

### `"QuestID"`
Integer.

If this personal storage need to be unlocked by completing a certain Expansion quest then add the certain quest ID here.

### `"Reputation"`
Integer.

If this personal storage can only be accessed when the player has a certain reputation value then add the min. value here.


### `"Faction"`
String.

If this personal storage can only be accessed when the player is in a certain faction then add the faction name here.

***
Example configuration JSON file:
```json
{
    "ConfigVersion": 0,
    "StorageID": 1,
    "ClassName": "ExpansionPersonalStorageChest",
    "DisplayName": "Jalovisco - Personal Storage",
    "DisplayIcon": "Backpack",
    "Position": [
        8617.609375,
        14.767378807067871,
        10521.810546875
    ],
    "Orientation": [
        -35.0,
        0.0,
        0.0
    ],
    "NeedUnlock": 1,
    "QuestID": 501,
    "Reputation": 0,
    "Faction": "Survivors"
}
```