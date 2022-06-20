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
## Action Objective Configuration Parameters:

Example:
```json
{
    "ConfigVersion": 1,
    "ID": 1,
    "ObjectiveType": 10,
    "ObjectiveText": "",
    "TimeLimit": -1,
    "ActionNames": [
        "ExpansionVehicleActionPickLock",
        "ExpansionActionPickVehicleLockBase",
        "ExpansionActionPickVehicleLock"
    ]
}
```
***
## AI Camp Objective Configuration Parameters:

Example:
```json
{
    "ConfigVersion": 1,
    "ID": 1,
    "ObjectiveType": 8,
    "ObjectiveText": "Kill all 10 bandits at the market location",
    "TimeLimit": -1,
    "AICamp": {
        "Positions": [
            [
                8091.22998046875,
                15.369999885559082,
                10832.400390625
            ],
            [
                8095.06982421875,
                15.619999885559082,
                10865.400390625
            ],
            [
                8121.9599609375,
                16.09000015258789,
                10850.599609375
            ],
            [
                8124.990234375,
                20.459999084472658,
                10852.5
            ],
            [
                8082.31982421875,
                15.369999885559082,
                10838.599609375
            ],
            [
                8123.080078125,
                15.300000190734864,
                10819.7001953125
            ],
            [
                8151.75,
                15.449999809265137,
                10815.7001953125
            ],
            [
                8165.89013671875,
                15.8100004196167,
                10840.5
            ],
            [
                8172.0,
                15.899999618530274,
                10886.2001953125
            ],
            [
                8117.52001953125,
                15.229999542236329,
                10864.7998046875
            ]
        ],
        "NPCSpeed": "RUN",
        "NPCMode": "HALT",
        "NPCFaction": "WEST",
        "NPCLoadoutFile": "BanditLoadout.json",
        "ClassNames": [
            "eAI_SurvivorM_Mirek",
            "eAI_SurvivorM_Denis",
            "eAI_SurvivorM_Boris",
            "eAI_SurvivorM_Cyril",
            "eAI_SurvivorM_Elias",
            "eAI_SurvivorM_Francis",
            "eAI_SurvivorM_Guo",
            "eAI_SurvivorM_Hassan",
            "eAI_SurvivorM_Indar",
            "eAI_SurvivorM_Jose",
            "eAI_SurvivorM_Kaito",
            "eAI_SurvivorM_Lewis",
            "eAI_SurvivorM_Manua",
            "eAI_SurvivorM_Niki",
            "eAI_SurvivorM_Oliver",
            "eAI_SurvivorM_Peter",
            "eAI_SurvivorM_Quinn",
            "eAI_SurvivorM_Rolf",
            "eAI_SurvivorM_Seth",
            "eAI_SurvivorM_Taiki",
            "eAI_SurvivorF_Linda",
            "eAI_SurvivorF_Maria",
            "eAI_SurvivorF_Frida",
            "eAI_SurvivorF_Gabi",
            "eAI_SurvivorF_Helga",
            "eAI_SurvivorF_Irena",
            "eAI_SurvivorF_Judy",
            "eAI_SurvivorF_Keiko",
            "eAI_SurvivorF_Eva",
            "eAI_SurvivorF_Naomi",
            "eAI_SurvivorF_Baty"
        ],
        "SpecialWeapon": 0,
        "AllowedWeapons": []
    }
}
```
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