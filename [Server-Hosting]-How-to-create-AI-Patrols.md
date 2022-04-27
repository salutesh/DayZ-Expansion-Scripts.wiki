# Disclaimer

Expansion AI is still at a very early stage of developpement, expect many features and settings to be changed.

Currently the system used previously by the mod Enfusion AI are still available in Expansion AI but it is very likely we will upgrade, rework and remove them with futur updates.

# 1) Finding PatrolSettings.json

The server must have been started at least ONCE and have the init_eAI.c installed as explained in the setting up guide.

Inside your server profile you should have a folder named `eAI` containing various files, including `PatrolSettings.json`. (the server profile is where you will find the crash logs, script logs, rpt, permissionframework, expansionmod, console.log and many other folders related to mods. This folder sadly can be renamed and can be found under many names like "config", "instance", "profile" or "sc" to only name a few)

# 2) Adding a new Patrol

Each patrols will have the follow config:
```
{
    "Faction": "EAST",
    "LoadoutFile": "MyLoadout.json",
    "NumberOfAI": 5,
    "Behaviour": "LOOP",
    "Speed": "JOG",
    "StartPos": [
        X,
        Y,
        Z
    ],
    "Waypoints": [
        [
            X,
            Y,
            Z
        ],
        [
            X,
            Y,
            Z
        ] <=== without a comma if it's the last waypoint
    ]
} <=== without a comma if it's the last patrol
```

### `Faction`
The setting allow you to specify in what faction this patrol of AI will be in. You can currently choose between this 4 factions:

- WEST -> Friendly toward CIVILIAN and WEST
- EAST -> Friendly toward CIVILIAN and EAST
- INSURGENT -> Hostile toward everyone
- CIVILIAN -> Friendly toward everyone

### `LoadoutFile`
The name of your loadout.json containing the weapons, outfits and gear they will carry with them. For example "HumanLoadout.json"

### `NumberOfAI`
How many AI will be in this patrol.

If you set this setting to a negative number, the system will spawn a random amount of AI between your number and 1.

For example -6 will tell the game to spawn between 1 and 6 AI.

### `Behaviour`
What will be the desiered Behaviour of your patrol ?

- HALT -> The Patrol won't move
- LOOP -> The Patrol will follow the Waypoints from the order start to finish
- REVERSE -> The Patrol will follow the Waypoints from the order finish to start

### `Speed`
What will be the maximum speed allowed for the AI of this patrol.

- WALK
- JOG 
- SPRINT

### `StartPos`
The starting position in X Y Z format. If this is set to 0 0 0, the system will take the first Waypoint as their spawn position

### `Waypoints`
A list of positions the patrols will have to go to.

___

This is how it should look like once configured
```json
{
    "Faction": "WEST",
    "LoadoutFile": "SoldierCDFLoadout.json",
    "NumberOfAI": 5,
    "Behaviour": "LOOP",
    "Speed": "WALK",
    "StartPos": [
        5237.821777,
        9.568775,
        2157.804199
    ],
    "Waypoints": [
        [
            5237.821777,
            9.568775,
            2157.804199
        ],
        [
            4887.835449,
            9.560701,
            2578.265625
        ],
        [
            4917.622559,
            9.539299,
            2599.980469
        ],
        [
            5264.27,
            9.44133,
            2184.67
        ]
    ]
}
```