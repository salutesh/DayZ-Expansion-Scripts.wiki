[Return to the overview "The Market System"](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/%5BServer-Hosting%5D-The-Market-System)

***

**IMPORTANT:**

To enable loading of trader entities/NPCs, use an Expansion mission and make sure `loadTraderNPCs` is set to `true` in your **Expansion.`<MapName>`\init.c** (this will be the default if you use an up-to-date mission, but you may have to enable it yourself if you use an older one)!

All trader entities/NPCs need to be configured using `.map` files in the following directory:

**mpmissions/Expansion.`<MapName>`/expansion/traders/MyTrader.map**

If you want to use the [Enfusion AI mod](https://steamcommunity.com/sharedfiles/filedetails/?id=2542638513) for trader NPCs, be aware that AI traders have a higher performance impact than static NPCs.

* The file is a simple text file that needs to follow our `.map` file format (see below).
* The file name can be what ever you want.


Every trader entity/NPC needs an entry (one line per trader entity) in one or several `.map` files in the following format:

    <TraderEntityClassName>.<TraderFileName>|<Position>|<Orientation>|<Gear>

Example:

    ExpansionTraderDenis.Weapons|11833.576172 140.605072 12469.492188|110.998260 0.000000 -0.000000|Jeans_Blue,TSHirt_Blue

`TraderEntityClassName`

This is the entity/NPC class name (in this example ExpansionTraderDenis).

`TraderFileName`

This is the trader configuration file name (in this example Weapons), without the JSON extension, that controls what the trader sells/buys. It is separated from the trader entity class name with a dot (`.`), much like a file extensions, but is the trader file's base name instead.
The TraderFileName parameter here needs to be the same as one of the configured trader JSON files from the trader settings folder (ExpansionMod\Traders).
For further information, please take a look at our Wiki page about the trader settings:
https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/%5BServer-Hosting%5D-Trader-Settings

`Position`

Either a single position vector or a list of vectors (delimited by commas `,`) aka waypoints. **Waypoints will only work if the entity is an eAI trader.**

`Orientation`

Single vector.

The direction the trader entity/NPC will be facing.

`Gear`

List of items that should be in the trader entity's inventory (i.e. clothes), delimited by comma (`,`). Attachments on items are possible by separating them from the main item with plus signs `+`. E.g. `BeanieHat_Pink,Jeans_Blue,TShirt_Red,AKM+Mag_AKM_30Rnd+KobraOptic,Mag_AKM_30Rnd`
***Note that giving weapons to traders will only work correctly for eAI traders, so do not spawn any weapons on NPCs if you don't use the AI versions!***


***

List of default static trader entities:

    ExpansionTraderPumpkin
    ExpansionTraderZucchini
    ExpansionExchangeMachine
    ExpansionTraderLockerClosedBlueV1
    ExpansionTraderLockerClosedBlueV2
    ExpansionTraderLockerClosedBlueV3
    ExpansionTraderLockerClosedV1
    ExpansionTraderLockerClosedV2
    ExpansionTraderLockerClosedV3

List of default static trader NPCs:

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

List of default Enfusion AI trader NPCs:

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
