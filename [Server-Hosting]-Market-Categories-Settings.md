Last updated the 22th of June 2021 - [Return to the summary](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/%5BServer-Hosting%5D-Server-settings/)

***

### "m_Version"
Integer.

Contains the current setting version number, never change this value unless you know what you are doing.

### "m_FileName"
String.

Contains the .json file name of the market category setting file, always has to be the same as the file name.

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
* "SpawnAttachments": **String array that contains all the class names of the items that will be attached by default when the item/vehicle gets buyed and the player decides to buy the item with its default attachments. So far we have added the vehicle parts by default to every vehicle in this array. However this also works with weapons if you want to create default weapon loadouts.**
* "Variants": **String array that contains all the class names of the items that will be displayed as a variant for this base item.**
If you have for example different color variations for an item then you can add these items into this array and they will get displayed in a dropdown menu in the detailed market item section when ever the base item has been seleced. By default a variation item will take over all the min/max price and min/max stock threshold configurations from the base item. If you want to have a different min/max price or min/max stock threshold configuration for a variation item then item needs a own entry in the "Items" array with the desired configuration.**

# Raw files

https://github.com/ExpansionModTeam/DayZ-Expansion-Settings/tree/market/Market