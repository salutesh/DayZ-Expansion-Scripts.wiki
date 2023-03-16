`WORK IN PROGRESS - Please note that the content of this page may chage in the future and is not final!`

## File Information:
You can name a objective configuration file to what ever you want as long as it has the .json file extention and is placed in the related objective configurations folder.

## Main Objective Configuration Parameters:
### `"ConfigVersion"`
Integer.

Current config file verstion. NEVER CHANGE THIS!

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
There is different objective types that all do something different when added to a quest and every objective has a different configuration depending on the objective type:
```
TARGET = Quest player/s will need to kill certain amount of mobs/players. (Optional: With a special weapon).
TRAVEL = Quest player/s will need to go to location XY.
COLLECT = Quest player/s will need to collect/find a certain amount of an item. 
DELIVERY = Quest player will need to deliver a given item to a certain position and NPC.
TREASUREHUNT = Quest player/s will need to find a certain location that contains a stashed treasure.
AIPATROL = Quest player/s will need to clear a AI patrol. (Optional: With a special weapon).
AICAMP = Quest player/s will need to clear a AI Camp. (Optional: With a special weapon).
AIVIP = Quest player/s will need to protect and escort a AI to a certain location.
ACTION = Quest player/s will need to execute a certain Action.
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
    "ConfigVersion": 18,
    "ID": 10,
    "ObjectiveType": 10,
    "ObjectiveText": "Activate the flax flow control panel in A-3:",
    "TimeLimit": -1,
    "ActionNames": [
        "ActionFlaxControlPanel"
    ],
    "AllowedClassNames": [],
    "ExcludedClassNames": [],
    "ExecutionAmount": 1
}
```
### `"ActionNames"`
Array[String].

Class names of the action classes that will trigger this objective.

### `"AllowedClassNames"`
Array[String].

Class names of items/entities that are allowed for this action objective.
Example: If we would add the name "PotatoSeed" in here and the player would need to execute the "Plant seed" action then the objective would only be completed when the player used a "PotatoSeed" for the plant action.

### `"ExcludedClassNames"`
Array[String].

Class names of items/entities that are not allowed for this action objective.
Example: If we would add the name "PotatoSeed" in here and the player would need to execute the "Plant seed" action then the objective would only be completed when the player used any seed but not when he used "PotatoSeed" for the plant action.

### `"ExecutionAmount"`
Integer.

Controls how many times the action need to be executed to compelte this objective.

***
## AI Camp Objective Configuration Parameters:

Example:
```json
{
    "ConfigVersion": 9,
    "ID": 1,
    "ObjectiveType": 8,
    "ObjectiveText": "Kill all 10 bandits at the marked location",
    "TimeLimit": -1,
    "AICamp": {
        "Positions": [
            [
                4351.330078125,
                307.0679931640625,
                6400.52001953125
            ],
            [
                4389.02978515625,
                302.802001953125,
                6391.77001953125
            ],
            [
                4416.669921875,
                301.97698974609377,
                6395.7001953125
            ],
            [
                4431.81982421875,
                298.9010009765625,
                6452.22021484375
            ],
            [
                4418.52001953125,
                299.6000061035156,
                6441.919921875
            ],
            [
                4475.16015625,
                295.2200012207031,
                6461.56982421875
            ],
            [
                4485.009765625,
                295.2200012207031,
                6466.97021484375
            ],
            [
                4435.5400390625,
                297.74700927734377,
                6470.2998046875
            ],
            [
                4556.2998046875,
                289.2749938964844,
                6390.83984375
            ],
            [
                4523.009765625,
                290.427001953125,
                6448.2998046875
            ]
        ],
        "NPCSpeed": "RUN",
        "NPCMode": "HALT",
        "NPCFaction": "West",
        "NPCLoadoutFile": "BanditLoadout.json",
        "NPCAccuracyMin": 0.0,
        "NPCAccuracyMax": 0.0,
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
    },
    "MinDistRadius": 50.0,
    "MaxDistRadius": 150.0,
    "DespawnRadius": 880.0,
    "CanLootAI": 1
}
```
### `"Positions"`
Array[Vector].
Positions where a AI unit will spawn at. The amount of vector positions in this array also controlls the amout of units the player/s has/have to kill to complete this objective.
### `"NPCSpeed"`
String.
NPC speed definition. Same as for AI patrol settings.
###`"NPCMode"`
String.
NPC mode definition. Same as for AI patrol settings.
### `"NPCFaction"`
String.
NPC faction definition. Same as for AI patrol settings.
### `"NPCLoadoutFile"`
String.
NPC loadout file. Same as for AI patrol settings.
### `"ClassNames"`
Array[String].
Class names that will be used to control kills. If a unit get killed that is not in this array the kill will not count for this objective.
### `"SpecialWeapon"`
Boolean.
If enabled the kills will only get counted when the killed unit has been killed with a weapon defined in the "AllowedWeapons" array.
### `"AllowedWeapons"`
Array[String]
If "SpecialWeapon" is enabled then this array controlls the allowed weapons the quest players can and need to use to kill the certain objective targets.
***
## AI Patrol Objective Configuration Parameters:

Example:
```json
{
    "ConfigVersion": 9,
    "ID": 1,
    "ObjectiveType": 7,
    "ObjectiveText": "Kill all 4 units of the bandit patrol at the marked location",
    "TimeLimit": -1,
    "AIPatrol": {
        "NPCUnits": 4,
        "Waypoints": [
            [
                6914.7001953125,
                403.0270080566406,
                11381.7001953125
            ],
            [
                6931.27001953125,
                399.8599853515625,
                11456.7001953125
            ],
            [
                6891.919921875,
                397.4549865722656,
                11496.099609375
            ],
            [
                6850.8798828125,
                399.1470031738281,
                11468.099609375
            ],
            [
                6883.97998046875,
                403.1919860839844,
                11380.7998046875
            ]
        ],
        "NPCSpeed": "WALK",
        "NPCMode": "REVERSE",
        "NPCFaction": "West",
        "NPCFormation": "RANDOM",
        "NPCLoadoutFile": "BanditLoadout.json",
        "NPCAccuracyMin": 0.0,
        "NPCAccuracyMax": 0.0,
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
    },
    "MinDistRadius": 50.0,
    "MaxDistRadius": 150.0,
    "DespawnRadius": 880.0,
    "CanLootAI": 1
}
```
***
## AI VIP Objective Configuration Parameters:

Example:
```json
{
    "ConfigVersion": 9,
    "ID": 1,
    "ObjectiveType": 9,
    "ObjectiveText": "Bring the VIP to the marked location.",
    "TimeLimit": -1,
    "Position": [
        3193.590087890625,
        296.7070007324219,
        6090.56982421875
    ],
    "MaxDistance": 20.0,
    "AIVIP": {
        "NPCClassName": "",
        "NPCSpeed": "RUN",
        "NPCMode": "HALT",
        "NPCFaction": "Passive",
        "NPCLoadoutFile": "BanditLoadout.json"
    },
    "MarkerName": "Escort VIP",
    "ShowDistance": 1
}
```
***
## Collection Objective Configuration Parameters:

Example:
```json
{
    "ConfigVersion": 9,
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
## Crafting Objective Configuration Parameters:

Example:
```json
{
    "ConfigVersion": 9,
    "ID": 1,
    "ObjectiveType": 11,
    "ObjectiveText": "",
    "TimeLimit": -1,
    "ItemNames": [
        "ImprovisedFishingRod"
    ]
}
```
***
## Delivery Objective Configuration Parameters:

Example:
```json
{
    "ConfigVersion": 9,
    "ID": 1,
    "ObjectiveType": 5,
    "ObjectiveText": "Deliver the note to Steve",
    "TimeLimit": -1,
    "Deliveries": [
        {
            "Amount": 1,
            "ClassName": "ExpansionQuestItemPaper"
        }
    ],
    "Position": [
        3193.590087890625,
        296.7070007324219,
        6090.56982421875
    ],
    "MaxDistance": 20.0,
    "MarkerName": "Talk to Steve",
    "ShowDistance": 1
}
```
***
## Target Objective Configuration Parameters:

Example:
```json
{
    "ConfigVersion": 9,
    "ID": 1,
    "ObjectiveType": 2,
    "ObjectiveText": "Kill 10 Infected with a sledgehammer",
    "TimeLimit": -1,
    "Position": [
        2596.699951171875,
        306.1000061035156,
        6378.47021484375
    ],
    "MaxDistance": 150.0,
    "Target": {
        "Amount": 10,
        "ClassNames": [
            "ZmbM_CitizenASkinny_Base",
            "ZmbM_CitizenASkinny_LT_Base",
            "ZmbM_CitizenBFat_Base",
            "ZmbM_ClerkFat_Base",
            "ZmbM_ClerkFat_LT_Base",
            "ZmbM_CommercialPilotOld_Base",
            "ZmbM_CommercialPilotOld_LT_Base",
            "ZmbM_ConstrWorkerNormal_Base",
            "ZmbM_DoctorFat_Base",
            "ZmbM_FarmerFat_Base",
            "ZmbM_FarmerFat_LT_Base",
            "ZmbM_FirefighterNormal_Base",
            "ZmbM_FishermanOld_Base",
            "ZmbM_HandymanNormal_Base",
            "ZmbM_HeavyIndustryWorker_Base",
            "ZmbM_HermitSkinny_Base",
            "ZmbM_HikerSkinny_Base",
            "ZmbM_HunterOld_Base",
            "ZmbM_Jacket_Base",
            "ZmbM_Jacket_LT_Base",
            "ZmbM_JoggerSkinny_Base",
            "ZmbM__Runner_Base",
            "ZmbM_JournalistSkinny_Base",
            "ZmbM_MechanicSkinny_Base",
            "ZmbM_MotobikerFat_Base",
            "ZmbM_OffshoreWorker_Base",
            "ZmbM_ParamedicNormal_Base",
            "ZmbM_PatientSkinny_Base",
            "ZmbM_PolicemanFat_Base",
            "ZmbM_PolicemanSpecForce_Base",
            "ZmbM_priestPopSkinny_Base",
            "ZmbM_PrisonerSkinny_Base",
            "ZmbM_SkaterYoung_Base",
            "ZmbM_SkaterYoung_LT_Base",
            "ZmbM_SurvivorDean_Base",
            "ZmbM_VillagerOld_Base",
            "ZmbM_VillagerOld_LT_Base",
            "ZmbF_BlueCollarFat_Base",
            "ZmbF_CitizenANormal_Base",
            "ZmbF_CitizenANormal_LT_Base",
            "ZmbF_CitizenBSkinny_Base",
            "ZmbF_Clerk_Normal_Base",
            "ZmbF_ClerkFat_Base",
            "ZmbF_Clerk_Normal_LT_Base",
            "ZmbF_DoctorSkinny_Base",
            "ZmbF_HikerSkinny_Base",
            "ZmbF_JoggerSkinny_Base",
            "ZmbF_Runner_Base",
            "ZmbF_JournalistNormal_Base",
            "ZmbF_JournalistNormal_LT_Base",
            "ZmbF_MechanicNormal_Base",
            "ZmbF_MilkMaidOld_Base",
            "ZmbF_MilkMaidOld_LT_Base",
            "ZmbF_NurseFat_Base",
            "ZmbF_ParamedicNormal_Base",
            "ZmbF_PatientOld_Base",
            "ZmbF_PoliceWomanNormal_Base",
            "ZmbF_ShortSkirt_Base",
            "ZmbF_ShortSkirt_LT_Base",
            "ZmbF_SkaterYoung_Base",
            "ZmbF_SkaterYoung_LT_Base",
            "ZmbF_SurvivorNormal_Base",
            "ZmbF_SurvivorNormal_LT_Base",
            "ZmbF_VillagerOld_Base",
            "ZmbF_VillagerOld_LT_Base"
        ],
        "CountSelfKill": 0,
        "SpecialWeapon": 1,
        "AllowedWeapons": [
            "SledgeHammer"
        ],
        "ExcludedClassNames": []
    }
}
```
***
## Travel Objective Configuration Parameters:

Example:
```json
{
    "ConfigVersion": 9,
    "ID": 1,
    "ObjectiveType": 3,
    "ObjectiveText": "Get to the Village",
    "TimeLimit": -1,
    "Position": [
        4333.3701171875,
        311.77899169921877,
        6299.8798828125
    ],
    "MaxDistance": 20.0,
    "MarkerName": "Get to the Village",
    "ShowDistance": 1
}
```
***
## Treasure Hunt Objective Configuration Parameters:

Example:
```json
{
    "ConfigVersion": 9,
    "ID": 1,
    "ObjectiveType": 6,
    "ObjectiveText": "Find the location of the treasure",
    "TimeLimit": -1,
    "ShowDistance": 1,
    "TreasureHunt": {
        "Positions": [
            [
                2936.47998046875,
                350.40399169921877,
                6369.39013671875
            ],
            [
                3143.35009765625,
                365.7760009765625,
                6942.0400390625
            ],
            [
                5233.509765625,
                290.8810119628906,
                6246.3701171875
            ]
        ],
        "Items": {
            "Zucchini": 1,
            "MoneyRuble": 100
        }
    }
}
```
***