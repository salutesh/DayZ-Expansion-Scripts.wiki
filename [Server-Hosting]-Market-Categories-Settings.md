Last updated the 22th of June 2021 - [Return to the summary](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/%5BServer-Hosting%5D-Server-settings/)

***

### "m_Version"
Integer.

Contains the current setting version number, never change this value unless you know what you are doing.

### "m_FileName"
String.

Contains the .json file name of the market category setting file, always has to be the same as the file name.

### "CategoryID"
Integer.

Unique market category ID.
By default the system creates 60 different categories:

* ExpansionMarketExchange            ID: 0
* ExpansionMarketAmmo                ID: 1
* ExpansionMarketAmmoBoxes           ID: 2
* ExpansionMarketArmbands            ID: 3
* ExpansionMarketAssaultRifles       ID: 4
* ExpansionMarketBackpacks           ID: 5
* ExpansionMarketBandanas            ID: 6
* ExpansionMarketBatteries           ID: 7
* ExpansionMarketBelts               ID: 8
* ExpansionMarketBlousesAndSuits     ID: 9
* ExpansionMarketBoats               ID: 10
* ExpansionMarketBootsAndShoes       ID: 11
* ExpansionMarketButtstocks          ID: 12
* ExpansionMarketCaps                ID: 13
* ExpansionMarketCars                ID: 14
* ExpansionMarketCoatsAndJackets     ID: 15
* ExpansionMarketContainers          ID: 16
* ExpansionMarketDrinks              ID: 17
* ExpansionMarketElectronics         ID: 18
* ExpansionMarketSubmachineGuns      ID: 19
* ExpansionMarketExplosives          ID: 20
* ExpansionMarketEyewear             ID: 21
* ExpansionMarketFish                ID: 22
* ExpansionMarketFishing             ID: 23
* ExpansionMarketFood                ID: 24
* ExpansionMarketGhillies            ID: 25
* ExpansionMarketGloves              ID: 26
* ExpansionMarketHandguards          ID: 27
* ExpansionMarketHatsAndHoods        ID: 28
* ExpansionMarketHelicopters         ID: 29
* ExpansionMarketHelmets             ID: 30
* ExpansionMarketKits                ID: 31
* ExpansionMarketKnifes              ID: 32
* ExpansionMarketLaunchers           ID: 33
* ExpansionMarketLights              ID: 34
* ExpansionMarketLiquids             ID: 35
* ExpansionMarketLocks               ID: 36
* ExpansionMarketMagazines           ID: 37
* ExpansionMarketMasks               ID: 38
* ExpansionMarketMeat                ID: 39
* ExpansionMarketMedical             ID: 40
* ExpansionMarketMelee               ID: 41
* ExpansionMarketMuzzles             ID: 42
* ExpansionMarketNavigation          ID: 43
* ExpansionMarketOptics              ID: 44
* ExpansionMarketPants               ID: 45
* ExpansionMarketPistols             ID: 46
* ExpansionMarketRifles              ID: 47
* ExpansionMarketShirtsAndTShirts    ID: 48
* ExpansionMarketShotguns            ID: 49
* ExpansionMarketSkirtsAndDresses    ID: 50
* ExpansionMarketSniperRifles        ID: 51
* ExpansionMarketSupplies            ID: 52
* ExpansionMarketSweatersAndHoodies  ID: 53
* ExpansionMarketTents               ID: 54
* ExpansionMarketTools               ID: 55
* ExpansionMarketVegetables          ID: 56
* ExpansionMarketVehicleParts        ID: 57
* ExpansionMarketVests               ID: 58
* ExpansionMarketCrossbows           ID: 59
* ExpansionMarketEvent		   ID: 60

### "DisplayName"
String.

Display name of the market category that will be displayed on the categorie element within the market menu.

### "Items"
Array ExpansionMarketItem.

Class array that contains all the items and there needed data for the price and stock controll.

* "ClassName": **String class name of the item/object you want to add to this category.**
* "MaxPriceThreshold": **Integer maximum price the item can have.**
* "MinPriceThreshold": **Integer minimal price the item can have.**
* "MaxStockThreshold": **Integer maximum stock the item can have overall in the market.**
* "MinStockThreshold": **Integer minimal stock the item has in the market.**
* "PurchaseType": **0 - Normal Item || 1 - Vehicle**
* "SpawnAttachments": **String array that contains all the items that will be attached by default when the item/vehicle gets buyed and the player decides to buy the item with its default attachments. So far we have added the vehicle parts by default to every vehicle in this array.
However this also works with weapons if you want to create default weapon loadouts.**

# Raw files

https://github.com/ExpansionModTeam/DayZ-Expansion-Settings/tree/market/Market