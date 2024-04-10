[Return to the summary](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/%5BServer-Hosting%5D-Expansion-AI)

***

# 1) Finding AISettings.json

Inside your server profile go inside `ExpansionMod/Settings/AISettings.json` (the server profile is where you will find the crash logs, script logs, rpt, permissionframework, expansionmod, console.log and many other folders related to mods. This folder sadly can be renamed and can be found under many names like "config", "instance", "profile" or "sc" to only name a few)

# 2) Setting yourself Admin

Inside this file you will see a setting similar to this:
```json
"Admins":[]
```
You will need to give your [SteamID64](https://www.steamidfinder.com/) to make yourself admin

```json
"Admins":["76561198959715227"]
```
You can also make your friends admin as shown with this example:
```json
"Admins":[
    "76561198959715227",
    "76561198144647312",
    "76561198045934831",
    "76561197968396131",
    "76561198103677868"
]
```

# 3) Using the menu

The default key to open the menu is `T`

If you have allied AI following you, you can make them change formation, tell them to stop or rejoin formation and set or clear waypoints. As admin, you will also be able to spawn friendly or hostile AI from various factions as well as Zs and wolves/bears.