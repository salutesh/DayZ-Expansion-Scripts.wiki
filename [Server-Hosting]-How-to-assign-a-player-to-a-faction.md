[Return to the summary](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/%5BServer-Hosting%5D-Expansion-AI)

***

# 1) Finding AISettings.json

Inside your server profile go inside `ExpansionMod/Settings/AISettings.json` (the server profile is where you will find the crash logs, script logs, rpt, permissionframework, expansionmod, console.log and many other folders related to mods. This folder sadly can be renamed and can be found under many names like "config", "instance", "profile" or "sc" to only name a few)

# 2) Adding new PlayerFactions

Inside this file you will see a setting similar to this:
```json
"PlayerFactions":[]
```
This setting allows you to specify what faction your players will be in (randomly). You can currently choose between these factions:

- West -> Friendly toward Civilian and West
- East -> Friendly toward Civilian and East
- Raiders -> Hostile toward everyone, including other Raiders (unless they are part of the same group)
- Mercenaries -> Hostile toward everyone except other Mercenaries
- Civilian -> Friendly toward any faction that is not hostile to them (so by default, West, East, Civilian, Passive and Guards)
- Passive -> Always friendly toward others until attacked
- Guards -> Always friendly toward other guards, friendly toward other AI and players as long as they don't raise their weapon
- Shamans -> Friendly towards other shamans, won't attack or be attacked by Zs and animals

```json
"PlayerFactions":["West"]
```
```json
"PlayerFactions":["West","East","Raiders"]
```