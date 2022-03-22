Last updated the 8th of September 2021 - [Return to the summary](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/%5BServer-Hosting%5D-Server-settings/)

Unlike most other settings that may not be map-specific, you can find the SafeZoneSettings.json in your mpmission\dayzOffline.`<mapname>`\expansion\settings folder.

***

### `"m_Version"`
Integer.

Contains the current setting version number, **never** change this value unless you _really_ know what you are doing as it's used internally for automatic conversion of old settings whenever we change something.

### `"Enabled"`
Bool.

- 0 = Safezones will be turned off.
- 1 = Safezones will be enabled, however they still need to be configured.

### `"FrameRateCheckSafeZoneInMs"`
Integer. How often safezone checks for players, zombies and vehicles run. Should be left at default 0 (= check each tick) for best responsiveness. Granularity is 25ms.

### `"ActorsPerTick"`
Integer. How many safezone actors (players, zombies and vehicles combined) are checked each interval (`FrameRateCheckSafeZoneInMs`).

### `"CircleZones"`
Array. A list of Circles Zones acting as safezones.

```json
{
    "Type": 1,
    "Center": [
        3728.27001953125,
        403.0,
        6003.60009765625
    ],
    "Radius": 500.0
}
```

### `"CircleZones"` -> `"Type"`
Integrer. Used to tell the server what type of safezone it is (circular or polygon) by indicating 1 or 2. For a CircleZones it's 1

### `"CircleZones"` -> `"Center"`
Vector. The position of the Zone in a 3D space (X,Y,Z)

### `"CircleZones"` -> `"Radius"`
Float. The size of this zone in meters.

### `"PolygonZones"`
Array. A list of Polygones Zones acting as safezones.

```json
{
    "Type": 2,
    "Positions": [
        [
            12288.900390625,
            142.39999389648438,
            12804.400390625
        ],
        [
            12068.400390625,
            139.8000030517578,
            12923.400390625
        ],
        [
            11680.599609375,
            141.10000610351563,
            12650.599609375
        ],
        [
            11805.2998046875,
            146.3000030517578,
            12258.900390625
        ],
        [
            12327.7001953125,
            140.0,
            12453.7998046875
        ]
    ]
}
```

### `"PolygonZones"` -> `"Type"`
Integer. Used to tell the server what type of safezone it is (circular or polygon) by indicating 1 or 2. For a PolygonZones it's 2

### `"PolygonZones"` -> `"Positions"`
Array of Vectors. A list of positions of the Zone in a 3D space (X,Y,Z)

### `"DisableVehicleDamageInSafeZone"`
Bool.

- 0 = Vehicles will take damage even when inside safezones.
- 1 = Vehicles can't be damaged inside safezones.

### `"EnableForceSZCleanup"`
Bool.

- 0 = Items dropped to the ground won't be removed automatically if in a safezone.
- 1 = Any items dropped to the ground in a safezone will be removed.

### `"ItemLifetimeInSafeZone"`
Integer. Items dropped in a safezone will have this lifetime instead of their default lifetime. This time is in second(s)

### `"ForceSZCleanup_ExcludedItems"`
Array. A list of classnames which cannot be impacted by the safezone cleanup system.

```json
"ForceSZCleanup_ExcludedItems": [
    "ClassName",
    "ClassName",
    "ClassName",
    "ClassName"
],
```

### `"ActorsPerTick"`
Integrer. Liquidrock please explain me what this setting is for so I can update the wiki, you forgot to document your changes in the code

# Raw file

https://github.com/ExpansionModTeam/DayZ-Expansion-Settings/blob/master/dayzoffline.example/expansion/settings/SafeZoneSettings.json