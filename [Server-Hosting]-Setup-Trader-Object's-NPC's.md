All the trader objects and NPCs need to be placed in the servers missions direcory on the following path:

**Expanssion.MAPNAME/expansion/traders/MyTrader.map**
* The file need to be a .map file.
* The file name can be what ever you want.


Every trader object/NPC need the following configuration:

    ExpansionTraderDenis.Weapons|11833.576172 140.605072 12469.492188|110.998260 0.000000 -0.000000|BallisticHelmet_Black,GorkaEJacket_Flat,GorkaPants_Flat,HikingBoots_Black,TacticalGloves_Black

* [String] ***ClassName.TraderName***

The first section of this name includes the object/NPC class name (in this example ExpansionTraderDenis) and the traders configuration name (Weapons). We need to combine both parameters like in the example (ExpansionTraderDenis.Weapons) so this parameter is valid.
The TraderName paramenter here need to be the same as one of the configured TraderName's from the trader settings files:
For futher information abozut the trader settings please take a look at out wiki page for the trader settings:
https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/%5BServer-Hosting%5D-Trader-Settings#tradername

* [Vector] ***Position***

Position of the object/NPC in the world.

* [Vector] ***Directon***

The direction the object/npc will faceing.

* [Array String] ***Gear and Attachments***

This controlls the gear the NPC will wear at the end when he has been placed in the world.
***Do not spawn any weapons on NPCs if you dont use the AI version of the NPCs.***


***

List of default static trader objects:

    ExpansionTraderPumpkin
    ExpansionTraderZucchini
    ExpansionExchangeMachine
    ExpansionTraderLockerClosedBlueV1
    ExpansionTraderLockerClosedBlueV2
    ExpansionTraderLockerClosedBlueV3
    ExpansionTraderLockerClosedV1
    ExpansionTraderLockerClosedV2
    ExpansionTraderLockerClosedV3

List of default trader NPCs:

    ExpansionTraderMirek
    ExpansionTraderDenis
    ExpansionTraderBoris
    ExpansionTraderCyril
    ExpansionTraderElias
    ExpansionTraderFrancis
    ExpansionTraderGuo
    ExpansionTraderHassan
    ExpansionTraderIndar
    ExpansionTraderJose
    ExpansionTraderKaito
    ExpansionTraderLewis
    ExpansionTraderManua
    ExpansionTraderNiki
    ExpansionTraderOliver
    ExpansionTraderPeter
    ExpansionTraderQuinn
    ExpansionTraderRolf
    ExpansionTraderSeth
    ExpansionTraderTaiki
    ExpansionTraderLinda
    ExpansionTraderMaria
    ExpansionTraderFrida
    ExpansionTraderGabi
    ExpansionTraderHelga
    ExpansionTraderIrena
    ExpansionTraderJudy
    ExpansionTraderKeiko
    ExpansionTraderEva
    ExpansionTraderNaomi

List of default enfusion AI trader NPCs:

    ExpansionTraderAIMirek
    ExpansionTraderAIDenis
    ExpansionTraderAIBoris
    ExpansionTraderAICyril
    ExpansionTraderAIElias
    ExpansionTraderAIFrancis
    ExpansionTraderAIGuo
    ExpansionTraderAIHassan
    ExpansionTraderAIIndar
    ExpansionTraderAIJose
    ExpansionTraderAIKaito
    ExpansionTraderAILewis
    ExpansionTraderAIManua
    ExpansionTraderAINiki
    ExpansionTraderAIOliver
    ExpansionTraderAIPeter
    ExpansionTraderAIQuinn
    ExpansionTraderAIRolf
    ExpansionTraderAISeth
    ExpansionTraderAITaiki
    ExpansionTraderAILinda
    ExpansionTraderAIMaria
    ExpansionTraderAIFrida
    ExpansionTraderAIGabi
    ExpansionTraderAIHelga
    ExpansionTraderAIIrena
    ExpansionTraderAIJudy
    ExpansionTraderAIKeiko
    ExpansionTraderAIEva
    ExpansionTraderAINaomi
