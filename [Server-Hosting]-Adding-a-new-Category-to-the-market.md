[Return to the overview "The Market System"](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/%5BServer-Hosting%5D-The-Market-System)

***

To add a new category you will need to create and configure one json file per categories. please note, a category **shouldn't** have items from another category.

Go to `DayZServer\ServerProfile (or config)\ExpansionMod\Market` and create a file named `MyCategory_Name.json`.

In this file add the following lines:
```json
{
    "m_Version": 12,
    "DisplayName": "My Category Name Players Will See",
    "Icon": "Deliver",
    "Color": "FBFCFEFF",
    "IsExchange": 0,
    "InitStockPercent": 75.0,
    "Items": [
        {
            "ClassName": "MyClassName",
            "MaxPriceThreshold": 30,
            "MinPriceThreshold": 15,
            "SellPricePercent": -1,
            "MaxStockThreshold": 250,
            "MinStockThreshold": 1,
            "QuantityPercent": -1,
            "SpawnAttachments": [
                "MyAttachment_Classname",
                "MyAttachment_Classname"
            ],
            "Variants": [
                "MyClassname_Variant",
                "MyClassname_Variant"
            ]
        }
    ]
}
```
## Color
This is using hex color coding. You can use online **hex color pickers** to find quickly the desired color you want to use.

https://www.color-hex.com/

## Icon
```
"Ambush"
"Animal Skull"
"Apple"
"Apple Core"
"Arrows"
"Axe"
"Arrow"
"Airdrop"
"Anomaly"
"Backpack"
"Bandage"
"Bandit"
"Batteries"
"Berries"
"Binoculars"
"Bolt"
"Bonfire"
"Bottle"
"Bow"
"Base"
"Boat"
"Book 1"
"Book 2"
"Broken Lighter"
"Bear"
"Car"
"Car 2"
"Craft"
"Can Of Beans Big"
"Can Of Beans Small"
"Car Keys"
"Carrot"
"Chain Saw"
"Chicken"
"Chocolate"
"Cigarets"
"Circuit Board"
"Cloth"
"Compass"
"Corn"
"Crowbar"
"Cow"
"Claw"
"Coins"
"Coins 2"
"Codelock"
"Deliver"
"Dinosaur Skull"
"Dry Wood"
"Drip"
"Ear"
"Eye"
"Error"
"Exclamationmark"
"Ellipse"
"Eatable Flowers"
"Electrical Tape"
"Empty Can"
"Fishing"
"Fireplace"
"Fish"
"Flare"
"Flare Gun"
"Flare Gun Ammo"
"Flashlight"
"Fox"
"Frying Pan"
"Grab"
"Group"
"Gas"
"Gas Mask"
"Golf Club"
"Goose"
"Grenade"
"Guitar"
"Gun"
"Gun Bullets"
"Heart"
"Hook"
"Helicopter"
"Hammer"
"Herbal Medicine"
"Home Made Grenade"
"Human Skull"
"Info"
"Infected 1"
"Infected 2"
"Insect"
"Knife"
"Kitchen Knife"
"Kitchen Knife Big"
"Ladder"
"Lantern"
"Lighter"
"Menu"
"Marker"
"Map"
"Map Marker"
"Moon"
"Machette"
"Matches"
"Medic Box"
"Mushrooms"
"Note"
"Nails"
"Open Hand"
"Orientation"
"Options"
"Pen"
"Persona"
"Pill"
"Paper Map"
"Paper"
"Pills"
"Pipe Wrench"
"Powder"
"Pumpkin"
"Questionmark"
"Questionmark 2"
"Radiation"
"Radio"
"Rabbit"
"Racoon"
"Radio"
"Rat"
"Rock 1"
"Rock 2"
"Rope"
"Skull 1"
"Skull 2"
"Skull 3"
"Star"
"Sun"
"Snow"
"Square"
"Shield"
"Saw"
"Scrap Metal"
"Screwdriver"
"Shotgun"
"Shotgun Bullets"
"Shovel"
"Soda"
"Soldier"
"Status"
"Territory"
"Trader"
"Tent"
"Thermometer"
"Tent"
"Vehicle Crash"
"Water 1"
"Water 2"
"Walkie Talkie"
"Water Jug"
"Wild Pork"
"Worms"
"Three Stick"
"Sleeping Bag"
"Slingshot"
"Molotov"
"Lizard"
"Cooked Meat 1"
"Cooked Meat 2"
"Cooked Meat 3"
"Collection Of Bolts"
"Collection Of Sticks 1"
"Collection Of Sticks 2"
"Collection Of Sticks 3"
"Collection Of Sticks 4"
```