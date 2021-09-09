![DayZ Expansion](https://i.imgur.com/cTbqjAr.png)

## Where to find the SafeZoneSettings

First go to your server Expansion settings and open the SafeZoneSettings.json file `\Profile (or config)\ExpansionMod\Settings`

![Server Expansion Settings Path](https://i.imgur.com/XfGvp38.png)

The file should look like this :
```json
{
    "m_Version": 4,
    "Enabled": 1,
    "FrameRateCheckSafeZoneInMs": 5000,
    "CircleZones": [
        {
            "Type": 1,
            "Center": [
                3728.27001953125,
                403.0,
                6003.60009765625
            ],
            "Radius": 500.0
        },
        {
            "Type": 1,
            "Center": [
                1143.1400146484376,
                6.900000095367432,
                2423.27001953125
            ],
            "Radius": 700.0
        }
    ],
    "PolygonZones": [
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
    ],
    "DisableVehicleDamageInSafeZone": 1,
    "EnableForceSZCleanup": 1,
    "ForceSZCleanupInterval": 60000,
    "ItemLifetimeInSafeZone": 900.0
}
```

# Adding a Circle Safezone

Add the following lines:

```json
    {
        "Type": 1,
        "Center": [
            3728.27001953125,
            403.0,
            6003.60009765625
        ],
        "Radius": 500
    },
```
- Currently circular safezones can only be `Type` of "1".
- `Center` is a array where you will need to specify the X Y Z coordinates of your safezone.
- `Radius` is the size in other words of your safezone (meters).

The easiest method we recommend you to do is to go at the location you want to add your safezone and open your admin tool to get this coordinates.

Think to remove the `,` in `},` at the last bracket.

# Adding a Polygon Safezone

Add the following lines (you have a picture to show how it should be done)
```json
    {
        "Type": 2,
        "Positions": [
            [
                6345,
                140.0,
                2181
            ],
            [
                6198,
                140.0,
                2433
            ],
            [
                6565,
                140.0,
                2945
            ],
            [
                7000,
                140.0,
                2521
            ]
        ]
    },
```
- Currently polygon safezones can only be `Type` of "2".
- `Positions` is a array where you will need to specify the X Y Z coordinates of your safezone. Since this is a polygon, you need to add multiple positions like in this example to create a polygon shape safezone.

The easiest method we recommend you to do is to go at the location you want to add your safezone and open your admin tool to get this coordinates.

You can also use the DayZ Editor mod if it's easier for you.

Think to remove the `,` in `},` at the last bracket.