# Disclaimer

Expansion AI is still at a very early stage of developpement, expect many features and settings to be changed.

Currently the system used previously by the mod Enfusion AI are still available in Expansion AI but it is very likely we will upgrade, rework and remove them with futur updates.

# 1) Finding eAISettings.json

You must start the server at least once and have at least one AI spawn once to generate this files !

Inside your server profile you should have a folder named `eAI`. (the server profile is where you will find the crash logs, script logs, rpt, permissionframework, expansionmod, console.log and many other folders related to mods. This folder sadly can be renamed and can be found under many names like "config", "instance", "profile" or "sc" to only name a few)

This folder should contain various files, including a `eAISettings.json`.

# 2) Setting yourself Admin

Inside this file you will see a setting similar to this:
```json
"Admins":[""]
```
You will need to give your [SteamID64](https://www.steamidfinder.com/) to make yourself admin

```json
"Admins":["76561198959715227"]
```
You can also make your friends admin as shown with this example:
```json
"Admins":["76561198959715227","76561198144647312","76561198045934831","76561197968396131","76561198103677868"]
```

# 3) Using the Debug Menu

The default key to open the menu is `T`

You will be able to spawn allied AI following you, make them change formation, tell them to follow you or spawn hostiles AI