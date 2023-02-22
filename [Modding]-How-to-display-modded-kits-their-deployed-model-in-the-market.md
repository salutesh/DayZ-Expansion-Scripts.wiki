[Return to the overview "The Market System"](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/%5BServer-Hosting%5D-The-Market-System)

***

Example **config.cpp**:
```c#
class CfgPatches
{
    class MyMod_MyCustomKits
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
	class Inventory_Base;

	//! Solution A: Add a new classname finishing with "_ExpansionMarketPreview" to display the exact name, description and model you want

	//! This is an example on how to add a preview for an entity that wouldn't normally be able to displayed
	class MyDeployableItem_ExpansionMarketPreview: HouseNoDestruct
	{
		displayName="My Text";
		descriptionShort="My Description";
		model="\DZ\structures\furniture\cases\locker\locker_closed_blue_v1.p3d";
	};

	//! Solution B: If it's a "kit" have another classname with the same name but without the word "kit" at the end

	//! If the item classname is named "kit" at the end of the classname
	//! The system will look for the same classname but without the "kit" at the end
	//! example: fencekit => fence
	class MyCustomItemKit: Inventory_Base
	{
		//! your kit config
	};
	class MyCustomItem_Kit: Inventory_Base // also possible
	{
		//! your kit config
	};
	class MyCustomItem: Inventory_Base
	{
		//! your item config
	};
};