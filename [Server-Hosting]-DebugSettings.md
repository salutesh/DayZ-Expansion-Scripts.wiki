Last updated the 3rd of February 2022 - [Return to the summary](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/%5BServer-Hosting%5D-Server-settings/)

This file is only for technical use, if you are not a modder it is recommended to ignore this file.

***

### `"m_Version"`
Integer.

Contains the current setting version number, **never** change this value unless you _really_ know what you are doing as it's used internally for automatic conversion of old settings whenever we change something.

### `"ShowVehicleDebugMarkers"`
Bool.

- 0 = Will not do what 1 do and instead do nothing.
- 1 = Every vehicles on the map will have a marker displayed on the map on their position.

### `"DebugVehicleSync"`
Integrer.

- 0 = CLIENT ONLY
- 1 = ALWAYS

### `"DebugVehicleTransformSet"`
Integrer.

- 0 = SET
- 1 = PHYSICS

### `"DebugVehiclePlayerNetworkBubbleMode"`
Integrer.

- 0 = NONE
- 1 = CREATE
- 2 = CREATE/DESTROY

# Raw file

https://github.com/ExpansionModTeam/DayZ-Expansion-Settings/blob/master/Profile/Settings/DebugSettings.json