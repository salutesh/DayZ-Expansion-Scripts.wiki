[Return to the quest objectives](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/%5BServer-Hosting%5D-Quest-Objectives-Configuration)

Example Configuration:
```json
{
    "ConfigVersion": 26,
    "ID": 1,
    "ObjectiveType": 11,
    "ObjectiveText": "Craft an improvised fishing rod",
    "TimeLimit": -1,
    "Active": 1,
    "ItemNames": [
        "ImprovisedFishingRod"
    ],
    "ExecutionAmount": 1
}
```
### `"ItemNames"`
Array[String].

Class names of the items the player can craft to complete this objective.

### `"ExecutionAmount"`
Integer.

How many times does the crafting action need to be executed to complete the objective?