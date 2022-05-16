# Disclaimer

This guide has been prepared for the upcoming DayZ Expansion AI update. Use this guide until the update dropped:

https://github.com/Degrath/Expansion-AI-mod-mission-files-and-setup-directions

It is not anymore required to follow this steps unless if you want to use the **old** init_eAI.c

All the patrol settings can be found in your mpmissions/dayzoffline.mapname/expansion/settings/aipatrolsettings.json

for more informations please check our server settings page.

# 1) Downloading the required mods 

[DayZ Expansion AI](https://steamcommunity.com/sharedfiles/filedetails/?id=2792982069) require:
- [CF](https://steamcommunity.com/workshop/filedetails/?id=1559212036)
- [Dabs Framework](https://steamcommunity.com/workshop/filedetails/?id=2545327648)
- [DayZ-Expansion-Core](https://steamcommunity.com/sharedfiles/filedetails/?id=2291785308) (if you are not using DayZ Expansion Bundle)

# 2) Init.c

Inside your init.c (mpmissions/dayzoffline.mapname/init.c), add this line at the very top of your file
```c
#include "$profile:ExpansionMod\\AI\\Patrols\\init_eAI.c"
```
And inside the function **main()** add the following line:
```c
CreateModdedPatrolSettings();
```

Example:
```c
#include "$profile:ExpansionMod\\AI\\Patrols\\init_eAI.c"

void main()
{
	CreateModdedPatrolSettings();
```

# 3) Init_eAI.c

*(the server profile is where you will find the crash logs, script logs, rpt, permissionframework, expansionmod, console.log and many other folders related to mods. This folder sadly can be renamed and can be found under many names like "config", "instance", "profile" or "sc" to only name a few)*

Go to Server profile/ExpansionMod/AI/ and create a folder named "Patrols". You will need the `init_eAI.c` file inside the folder you just created.

Download link: https://cdn.discordapp.com/attachments/963589037745119282/975888876398862336/init_eAI.c