[Return to the overview "The Market System"](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/%5BServer-Hosting%5D-The-Market-System)

***

If you plan to add your custom trader entities for the Expansion Market system you can find some examples for the needed
object configuration as well as the needed script classes for NPCs here.

Example **config.cpp**:
```c#
class CfgPatches
{
    class MyMod_Market_ATM
    {
        units[]={};
        weapons[]={};
        requiredVersion=0.1;
        requiredAddons[]=
        {
            "DZ_Data"
        };
    };
};
class CfgVehicles
{
	class HouseNoDestruct;
	class MyCustomATM: HouseNoDestruct
	{
		scope=1;
		vehicleClass = "Expansion_Static";
		model="\DZ\structures\furniture\cases\locker\locker_closed_blue_v1.p3d";
	};
};
```
Script class example for a ATM in the `4_World` script module of your mod:
```c#
class MyCustomATM: ExpansionATMBase {};
```