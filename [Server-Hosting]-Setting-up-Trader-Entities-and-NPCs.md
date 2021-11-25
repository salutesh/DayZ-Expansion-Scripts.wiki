[Return to the overview "The Market System"](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/%5BServer-Hosting%5D-The-Market-System)

***

# 0) Mission Setup

Download this template and follow the instructions meant to make your mission compatible for the expansion market:

https://github.com/ExpansionModTeam/DayZ-Expansion-Missions

# 1) Setting up a Trader

You will need the following informations for your futur trader:
- Trader Classname
- Trader Type (is it a vehicle trader, a weapon trader or a clothing trader for example)
- Position
- Orientation
- The gear (outfit) you will give to your trader (classnames)

You can use the mod [DayZ Editor](https://steamcommunity.com/sharedfiles/filedetails/?id=2250764298) while loading the DayZ Expansion Market (and it's required mods) to place and configure your traders.

You can also use any admin tools or map editing tools to do the same steps.

```TraderClassName.TraderType|Position|Orientation|Gear```

```TraderClassName.TraderType|X Y Z|Rotation Yaw Pitch|Gear```

Example:

```ExpansionTraderDenis.Weapons|11833.576172 140.605072 12469.492188|110.998260 0.000000 -0.000000|Jeans_Blue,TSHirt_Blue```

## 1.A) What are the Trader classnames ?

All this classnames can be used as a Trader you can interact with. You can pick as many times the same classname for different traders

List of default static trader entities:
```
ExpansionTraderPumpkin
ExpansionTraderZucchini
ExpansionExchangeMachine
ExpansionTraderLockerClosedBlueV1
ExpansionTraderLockerClosedBlueV2
ExpansionTraderLockerClosedBlueV3
ExpansionTraderLockerClosedV1
ExpansionTraderLockerClosedV2
ExpansionTraderLockerClosedV3
```

List of default static trader NPCs:
```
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
```

List of default [Enfusion AI](https://steamcommunity.com/sharedfiles/filedetails/?id=2542638513) trader NPCs (require the mod [Enfusion AI](https://steamcommunity.com/sharedfiles/filedetails/?id=2542638513)) :
```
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
```

## 1.B) How to get the Trader Type ?

Go to `DayZServer\ServerProfile (or config or SC)\ExpansionMod\Traders` and open the desired json file.

At the line 3 you should see the following line:

```"TraderName": "Weapons",```

**Weapons** is your TraderType in this example.

# 2) Adding a Trader

Go to `mpmissions/dayzOffline.MapName/expansion/traders/` and create a file with the format `.map`

For example `MyKamenkaTraders.map`

Inside this file add your new trader you prepared with the step 1 of this guide.

```ExpansionTraderDenis.Weapons|11833.576172 140.605072 12469.492188|110.998260 0.000000 -0.000000|Jeans_Blue,TSHirt_Blue```

You can add as many traders in this file. One trader = one line