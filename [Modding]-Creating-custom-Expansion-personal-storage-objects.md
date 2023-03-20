[Return to the summary](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/Expansion-Personal-Storage/)

***
If you plan to add your custom personal storage object for the Expansion Personal Storage system you can find some examples for the needed
object configuration as well as the needed script classes for the object here.

Example **config.cpp**:
```c#
class CfgPatches
{
    class MyMod_PersonalStorage_Objects
    {
        units[]={};
        weapons[]={};
        requiredVersion=0.1;
        requiredAddons[]=
        {
            "DayZExpansion_PersonalStorage_Objects"
        };
    };
};

class CfgVehicles
{
	class ExpansionPersonalStorageBase;
	class ExpansionPersonalStorageBase: ExpansionStaticObjectBase
	{
		scope = 0;
		forceFarBubble = "true";
	};
	class MY_PERSONAL_STROAGE: ExpansionPersonalStorageBase
	{
		scope = 1;
		model = "\DZ\gear\camping\sea_chest.p3d";
	};
};
```
Script class example for a personal storage object in the `4_World` script module of your mod:
```c#
class MY_PERSONAL_STROAGE: ExpansionPersonalStorageBase {};
```