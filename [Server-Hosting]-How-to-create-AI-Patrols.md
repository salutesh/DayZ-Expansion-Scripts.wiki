# 1) Finding AIPatrolSettings.json

Inside your `mpmissions/dayzoffline.mapname/expansion/settings/` you will find the **AIPatrolSettings.json**

# 2) Adding a new Patrol

Each patrols will have the follow config:
```
{
    "Faction": "WEST",
    "LoadoutFile": "MyLoadout.json",
    "NumberOfAI": 5,
    "Behaviour": "LOOP",
    "Speed": "WALK",
    "UnderThreatSpeed": "SPRINT",
    "RespawnTime": -2.0,
    "MinDistRadius": -2.0,
    "MaxDistRadius": -2.0,
    "WaypointsSpreadRadius": -100.0,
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
    ],
    "CanBeLooted": 1,
    "UnlimitedReload": 1,
    "Chance": 1.0
} <=== without a comma if it's the last waypoint
```

### `Faction`
The setting allow you to specify in what faction this patrol of AI will be in. You can currently choose between this 4 factions:

- WEST -> Friendly toward CIVILIAN and WEST
- EAST -> Friendly toward CIVILIAN and EAST
- INSURGENT -> Hostile toward everyone, including other insurgents (unless they are part of the same group)
- CIVILIAN -> Friendly toward any faction that is not hostile to them (so by default, WEST, EAST, CIVILIAN and GUARDS)
- GUARDS -> Always friendly toward other guards, friendly toward other AI and players as long as they don't raise their weapon

### `LoadoutFile`
The name of your loadout.json containing the weapons, outfits and gear they will carry with them. For example "HumanLoadout.json" or "HumanLoadout"

### `NumberOfAI`
How many AI will be in this patrol.

If you set this setting to a negative number, the system will spawn a random amount of AI between your number and 1.

For example -6 will tell the game to spawn between 1 and 6 AI.

### `Behaviour`
What will be the desiered Behaviour of your patrol ?

- HALT -> The Patrol won't move
- HOLD -> Same as HALT
- LOOP -> The Patrol will follow the Waypoints from the order start to finish
- PATROL -> Same as LOOP
- REVERSE -> The Patrol will follow the Waypoints from the order finish to start
- HOLD OR PATROL -> The patrol will spawn with a random behaviour between LOOP and HALT

### `Speed`
What will be the maximum speed allowed for the AI of this patrol.

- STATIC
- WALK
- JOG 
- SPRINT
- RANDOM -> will give a result between WALK and SPRINT

### `UnderThreatSpeed`
What will be the maximum speed allowed for the AI of this patrol when in combat.

- STATIC
- WALK
- JOG 
- SPRINT
- RANDOM -> will give a result between WALK and SPRINT

### `RespawnTime`
How long until this patrol can respawn ?

- If set to -1 they won't respawn
- If set to -2 will use the RespawnTime setting used on the top of the config file.

### `MinDistRadius`
The minimum distance required from a player to spawn. If a player is closer than MinDistRadius meters, then the patrol won't spawn

- If set to -2 will use the MinDistRadius setting used on the top of the config file.

### `MaxDistRadius`
The maxiumdistance required from a player to spawn. If a player is further away than MaxDistRadius meters, then the patrol won't spawn

- If set to -2 will use the MinDistRadius setting used on the top of the config file.

### `WaypointsSpreadRadius`
This setting allow you to make each of your waypoints randomized in a radius defined by WaypointsSpreadRadius. If you want your waypoints to be accurate, keep this setting at 0.

- If more greater than 1, then it will pick a random location around each waypoints in a radius of WaypointsSpreadRadius meters.
- If 0, it will always be the exact position provided for each waypoints (in short this system will be disabled)
- If lesser than 1 then it will pick a random location around each waypoints in a radius of WaypointsSpreadRadius meters. But WaypointsSpreadRadius will change for every waypoints and will take a value between -1 and the value you have set WaypointsSpreadRadius.

### `StartPos`
The starting position in X Y Z format. If this is set to 0 0 0, the system will take the first Waypoint as their spawn position

### `Waypoints`
A list of positions the patrols will have to go to.

### `CanBeLooted`
If set to 1, AI can be looted once dead. If set to 0, they cannot be looted (the item in their hand can still be taken)

### `UnlimitedReload`
If set to 1, AI will have "infinite ammo". If set to 0, they will use the ammo/mags they will have

### `Chance`
can go between 0.0 and 1.0. 0 being 0% and 1.0 being 100% chance to spawn this group

___

This is how it should look like once configured
```json
{
    "Faction": "WEST",
    "LoadoutFile": "BDUSoldierLoadout.json",
    "NumberOfAI": 5,
    "Behaviour": "LOOP",
    "Speed": "WALK",
    "UnderThreatSpeed": "SPRINT",
    "RespawnTime": -2.0,
    "MinDistRadius": -2.0,
    "MaxDistRadius": -2.0,
    "WaypointsSpreadRadius": -100.0,
    "StartPos": [
        4211.22265625,
        109.02338409423828,
        6382.064453125
    ],
    "Waypoints": [
        [
            4211.22265625,
            109.02338409423828,
            6382.064453125
        ],
        [
            4151.66259765625,
            105.45065307617188,
            6080.29443359375
        ],
        [
            4160.9716796875,
            105.41259765625,
            6035.10302734375
        ],
        [
            4160.69921875,
            106.25148010253906,
            5906.830078125
        ],
        [
            4107.86279296875,
            108.93052673339844,
            5898.48291015625
        ],
        [
            4057.258056640625,
            114.17473602294922,
            5584.595703125
        ],
        [
            4084.56005859375,
            113.232421875,
            5494.5400390625
        ],
        [
            4079.30810546875,
            113.80116271972656,
            5435.953125
        ],
        [
            4081.73583984375,
            113.40250396728516,
            5385.576171875
        ],
        [
            4067.26611328125,
            109.78838348388672,
            4904.5087890625
        ],
        [
            4126.5048828125,
            107.37117767333985,
            4647.12890625
        ]
    ],
    "CanBeLooted": 1,
    "UnlimitedReload": 1,
    "Chance": 1.0
}
```