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
#include "$CurrentDir:mpmissions/dayzOffline.chernarusplus/AI/init_eAI.c"
```
And inside the function **main()** add the following line:
```c
InitDynamicPatrols();
```

Example:
```c
#include "$CurrentDir:mpmissions/dayzOffline.chernarusplus/AI/init_eAI.c"

void main()
{
	InitDynamicPatrols();
```

## B) Init_eAI.c

Inside your mission (mpmissions/dayzoffline.mapname/) create a folder named `AI`.

And inside this **AI** folder you will need the `init_eAI.c` file.


Guide still not finished, this link should give you everything you need:

https://github.com/Degrath/Expansion-AI-mod-mission-files-and-setup-directions