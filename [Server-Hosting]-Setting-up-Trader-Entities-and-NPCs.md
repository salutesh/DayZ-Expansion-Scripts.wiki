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

You can use special keywords to influence some properties of a trader. Example to set trader name to "Mark" and use the loadout "MyTraderLoadout":

```ExpansionTraderDenis.Weapons|11833.576172 140.605072 12469.492188|110.998260 0.000000 -0.000000|name:Mark,loadout:MyTraderLoadout```

For AI traders, you can also assign a different faction:

```ExpansionTraderDenis.Weapons|11833.576172 140.605072 12469.492188|110.998260 0.000000 -0.000000|name:Mark,loadout:MyTraderLoadout,faction:Guards```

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

# 3) Adding/Chaning the Trader Icon

You probably have noticed by now a line mentionning a "TraderIcon".

(in this case we are talking about this line)

`TraderIcon": "My Icon Name",`

All you have to do is to replace "My Icon Name" to one of the icons listed bellow:

```
"Arrow"
"Error"
"Airdrop"
"Car"
"Deliver"
"Radiation"
"Trader"
"Water 1"
"Water 2"
"Infected 1"
"Infected 2"
"Skull 1"
"Skull 2"
"Skull 3"
"Helicopter"
"Base"
"Boat"
"Fishing"
"Territory"
"Bear"
"Claw"
"Drip"
"Ear"
"Eye"
"Fireplace"
"Heart"
"Hook"
"Info"
"Knife"
"Map"
"Marker"
"Map Marker"
"Orientation"
"Menu"
"Pen"
"Persona"
"Pill"
"Questionmark"
"Moon"
"Star"
"Sun"
"Ellipse"
"Tent"
"Thermometer"
"Book 1"
"Book 2"
"Note"
"Grab"
"Open Hand"
"Radio"
"Shield"
"Snow"
"Group"
"Vehicle Crash"
"Animal Skull"
"Apple"
"Apple Core"
"Arrows"
"Axe"
"Backpack"
"Bandage"
"Batteries"
"Berries"
"Kitchen Knife Big"
"Binoculars"
"Bolt"
"Bonfire"
"Bottle"
"Bow"
"Broken Lighter"
"Can Of Beans Big"
"Can Of Beans Small"
"Car Keys"
"Carrot"
"Chain Saw"
"Chicken"
"Chocolate"
"Cigarets"
"Cloth"
"Compass"
"Corn"
"Crowbar"
"Cow"
"Dinosaur Skull"
"Dry Wood"
"Eatable Flowers"
"Electrical Tape"
"Empty Can"
"Fish"
"Flare"
"Flare Gun"
"Flare Gun Ammo"
"Flashlight"
"Fox"
"Frying Pan"
"Gas"
"Gas Mask"
"Golf Club"
"Goose"
"Grenade"
"Guitar"
"Gun"
"Gun Bullets"
"Hammer"
"Herbal Medicine"
"Home Made Grenade"
"Human Skull"
"Insect"
"Kitchen Knife"
"Ladder"
"Lantern"
"Lighter"
"Machette"
"Paper Map"
"Matches"
"Medic Box"
"Mushrooms"
"Nails"
"Paper"
"Pills"
"Pipe Wrench"
"Powder"
"Pumpkin"
"Rabbit"
"Raccon"
"Radio"
"Rat"
"Rock 1"
"Rock 2"
"Rope"
"Saw"
"Scrap Metal"
"Screwdriver"
"Shotgun"
"Shotgun Bullets"
"Shovel"
"Soda"
"Tent Small"
"Walkie Talkie"
"Water Jug"
"Wild Pork"
"Worms"
```