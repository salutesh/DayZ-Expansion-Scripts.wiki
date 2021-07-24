
Example for a config.cpp:

    class CfgPatches
    {
        class MyMod_Market_Objects
        {
            units[]={};
            weapons[]={};
            requiredVersion=0.1;
            requiredAddons[]=
            {
                "DZ_Data",
                "DZ_Structures_Signs",
                "DZ_Animals_ursus_arctos",
                "DZ_Characters",
                "DZ_Characters_Zombies",
                "DayZExpansion_Market_Objects"
            };
        };
    };
    class CfgVehicles
    {
        //! Default base classes for our config
        // Make sure you include the correct base classes from here depending on the opbject you going to add.
        class SurvivorM_Denis;

        //! Static trader base class from expansion
        // Always add this in the class CfgVehicles of your config.cpp
        class ExpansionTraderStaticBase;
    
        //! Example for a static trader object
        class ExpansionTraderLockerClosedBlueV1: ExpansionTraderStaticBase
        {
            displayName="$STR_EXPANSION_VENDING_MACHINE";
            model="\DZ\structures\furniture\cases\locker\locker_closed_blue_v1.p3d";
            rotationFlags=12;
        };

        //! Example for a NPC trader
        class ExpansionTraderDenis: SurvivorM_Denis
        {
            scope = 2;
            displayName = "Denis";
            vehicleClass = "Expansion_Trader";
        };

        //! Example for a enfusion AI NPC trader
        class ExpansionTraderAIDenis: ExpansionTraderDenis {};
    };

Example code for a NPC trader in the 4_World script module of your mod:

    class ExpansionTraderDenis: ExpansionTraderNPCBase {};