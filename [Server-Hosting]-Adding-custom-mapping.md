![custom mapping](https://i.imgur.com/af8WSDT.jpg)

# Overview
You can [spawn objects](#spawning-objects) as well as [remove existing world objects](#removing-objects).

# Requirements:
DayZ-Editor (recommended)

--or--

COM (Community Offline Mode)

We will only show how to use COM here though.

# Using COM
First, make sure to have Expansion COM installed and functional
[https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/Setting-up-offline-mode](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/Setting-up-offline-mode)

## Placing Objects
Once in game in the offline mode you are able to bring up the COM menu by pressing "U" on your keyboard.
The menu will show up on the right side of your screen:
![COT Menu](https://i.imgur.com/a9LJ2W8.jpg)

Click on the first menu button to bring up the Items and Objects spawner menu:
![COT Menu](https://i.imgur.com/7fSgnx5.jpg)

Select the object you want to spawn in the list and doubleclick with the left mouse button on the position after that
to place the object on that position:
![COT Menu](https://i.imgur.com/K02pMDU.jpg)

You can manage and change your placed object in the Object Info menu:
![COT Menu](https://i.imgur.com/VduEw2o.jpg)

## Export
Once you have finished the placement of your objects you can export your work with a simple click on the Object Info menu button called "Export":
![COT Menu](https://i.imgur.com/hqS0Ugt.jpg)

This will copy all the lines to your clipboard.

Make sure you save your work if you want to keep it for later use by pressing the Save button!
This will create a file on your local drive with all the required information
(Example: C:\Users\username\Documents\DayZ\CommunityOfflineMode\Scenes\latest.json) so it can be used again in offline mode.

Once you have exported all the lines to your clipboard you will need to add them using `.map` files to your Expansion.WOLDNAME mission to so they work on your server.

# `.map` files

Expansion loads custom mapping and removals from simple text files with the extension `.map`
Create new `.map` file(s) in the directory:
Expansion.WORLDNAME\expansion\objects and paste in the exported lines. 
**The file can be named to what ever you want as the system will load every correct .map file that is in that folder!**

## Spawning objects

Example spawning ATMs at Green Mountain:

```
ExpansionATMLocker|3683.187744 402.672913 5981.407227|160.837372 -0.000000 -0.000000
ExpansionATM_1|3684.090820 402.672913 5981.735840|159.101990 0.000000 0.000000
ExpansionATM_2|3681.674805 402.672913 5983.201172|-111.389977 -0.000000 -0.000000
ExpansionATM_3|3682.115967 402.672913 5982.123047|-109.500908 -0.000000 -0.000000
```

First column is the classname of the object to be spawned. Second column is the position. Third column is the orientation (yaw/pitch/roll). An optional fourth column when set to `true` will light the object on fire if it is a fireplace or flare. An optional fifth column when set to `false` will make the object untakeable if it is a normal item (it is NOT recommended to spawn normal items in this way!).

## Removing objects

Example removing an existing world object:

```
-Land_House_1W02|4389.718262 304.723969 6460.789551
```

First column is the classname of the object preceded by a minus sign ("-") indicating that the object should be removed. The classname can contain a single asterisk ("*") as a placeholder character (e.g. `Land_House_*`). Second column is the position. An optional third column is the radius in meters (default 0.1).

# Troubleshooting
If you are using an old expansion mission, please **remove** the following lines...

...from the top of your init.c file:

```c
#include "$CurrentDir:\\mpmissions\\MISSION_NAME_HERE.enoch\\expansion\\ExpansionObjectSpawnTools.c"
#include "$CurrentDir:\\mpmissions\\MISSION_NAME_HERE\\expansion\\missions\\MissionConstructor.c"
```

...from inside the `void main()` function:

```c
	bool loadTraderObjects = false;
	bool loadTraderNPCs = false;

	string MissionWorldName = "empty";
	GetGame().GetWorldName(MissionWorldName);

	if (MissionWorldName != "empty")
	{
		//! Spawn mission objects and traders
		FindMissionFiles(MissionWorldName, loadTraderObjects, loadTraderNPCs);
	}
```