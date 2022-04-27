# Disclaimer

Expansion AI is still at a very early stage of developpement, expect many features and settings to be changed.

Currently the system used previously by the mod Enfusion AI are still available in Expansion AI but it is very likely we will upgrade, rework and remove them with futur updates.

# 1) Downloading the required mods

[DayZ Expansion AI](https://steamcommunity.com/sharedfiles/filedetails/?id=2792982069) require:
- [CF](https://steamcommunity.com/workshop/filedetails/?id=1559212036)
- [Dabs Framework](https://steamcommunity.com/workshop/filedetails/?id=2545327648)
- [DayZ-Expansion-Core](https://steamcommunity.com/sharedfiles/filedetails/?id=2291785308) (if you are not using DayZ Expansion Bundle)

# 2) Setting up your mpmissions

## A) Init.c

Inside your init.c (mpmissions/dayzoffline.mapname/init.c), add this line at the very top of your file
```c
#include "$profile:eAI\\init_eAI.c"
```
And inside the function **main()** add the following line:
```c
InitDynamicPatrols();
```

Example:
```c
#include "$profile:eAI\\init_eAI.c"

void main()
{
	InitDynamicPatrols();
```

## B) Init_eAI.c

Inside your server profile create a folder named `eAI`. (the server profile is where you will find the crash logs, script logs, rpt, permissionframework, expansionmod, console.log and many other folders related to mods. This folder sadly can be renamed and can be found under many names like "config", "instance", "profile" or "sc" to only name a few)

And inside this **eAI** folder you will need the `init_eAI.c` file.

Download link: https://cdn.discordapp.com/attachments/963589037745119282/968858620060115004/init_eAI.c

## C) Loadouts

Currently, the loadouts are not generated automaticaly when the server start. You can find a couple of community made loadouts here:

https://github.com/Degrath/Expansion-AI-mod-mission-files-and-setup-directions/tree/main/DayZ%20Server%20Folder/profiles/ExpansionMod/AI/Loadouts

this files will need to be in your `eAI` folder.

*Please note loadouts will be changed in the next Expanion AI update for a better system. We will update this guide when time will come.*