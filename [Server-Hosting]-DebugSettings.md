[Return to the summary](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/%5BServer-Hosting%5D-Server-settings/)

This file is only for technical use, if you are not a modder it is recommended to ignore this file.

***

### `"m_Version"`
Integer.

Contains the current setting version number, **never** change this value unless you _really_ know what you are doing as it's used internally for automatic conversion of old settings whenever we change something.

### `"ShowVehicleDebugMarkers"`
Bool.

UNUSED

### `"DebugVehicleSync"`
Integer.

UNUSED

### `"DebugVehicleTransformSet"`
Integer.

UNUSED

### `"DebugVehiclePlayerNetworkBubbleMode"`
Integer.

- 0 = NONE
- 1 = CREATE
- 2 = CREATE/DESTROY

### `"ServerUpdateRateLimit"`
Integer.

This setting is limiting server script update rate (ServerUpdateRateLimit) per seconds. 

- 0 = let the game handle normaly
- 60 = minimum allowed
- 200 = recomended speed

# Raw file

https://github.com/ExpansionModTeam/DayZ-Expansion-Settings/blob/master/Profile/Settings/DebugSettings.json