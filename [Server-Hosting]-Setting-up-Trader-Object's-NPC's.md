All the trader objects and NPCs need to be placed in the servers missions direcory on the following path:

**Expanssion.MAPNAME/expansion/traders/MyTrader.map**
* The file need to be a .map file.
* The file name can be what ever you want.


Every trader object/NPC need the following configuration:

    <TraderEntityClassName>.<TraderFileName>|<Position>|<Orientation>|<Gear> trader definition (one line per trader entity)
    ExpansionTraderDenis.Weapons|11833.576172 140.605072 12469.492188|110.998260 0.000000 -0.000000|Jeans_Blue

* [String] ***TraderEntityClassName***

The first section of this name includes the object/NPC class name (in this example ExpansionTraderDenis) and the traders configuration file name (Weapons). We need to combine both parameters like in the example (ExpansionTraderDenis.Weapons) so this parameter is valid.
The TraderFileName paramenter here need to be the same as one of the configured trader JSON files from the trader settings folder.
For futher information about the trader settings please take a look at out wiki page for the trader settings:
https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/%5BServer-Hosting%5D-Trader-Settings#m_filename

* [String] ***TraderEntityClassName***

* [Vector] ***TraderFileName***

JSON file name (without JSON extension) in ExpansionMod\Traders in server profile. Determines what the trader can sell/buy.

* [Vector] ***Orientation***

The direction the object/npc will faceing.

* [Array String] ***Gear***

List of items that should be in trader entity's inventory (i.e. clothes), delimited by comma (,). Attachment on items are possible by separating them from the main item with a plus sign +. E.g. BeanieHat_Pink,Jeans_Blue,TShirt_Red,AKM+Mag_AKM_30Rnd+KobraOptic,Mag_AKM_30Rnd (note that giving weapons to traders will only work correctly for eAI traders)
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
