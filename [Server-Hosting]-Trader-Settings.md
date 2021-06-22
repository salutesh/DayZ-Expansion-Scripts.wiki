Last updated the 22th of June 2021 - [Return to the summary](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/%5BServer-Hosting%5D-Server-settings/)

***

### "m_Version"
Integer.

Contains the current setting version number, never change this value unless you know what you are doing.

### "m_FileName"
String.

Contains the .json file name of the trader setting file, always has to be the same as the file name.

### "TraderName"
String.

Class name of the ExpansionTraderNPCBase NPC that will be used for this trader. 

The Trader NPC has to be a ExpansionTraderNPCBase.

We have created 30 different trader NPC with there classes and settings by default that you can adjust to your needs.

However if you want to add more traders some modding is required to add the new trader classes from the ExpansionTraderNPCBase.

### "DisplayName"
String.

Display name of the trader that will be displayed on the top of the market menu when using this trader.

### "Items"
Array String.

String array of items the trader will display when using it.

All informations for the market items you add here get picked from the market categories settings and the items get diplayed in there configured categories in the market menu.

# Raw files

https://github.com/ExpansionModTeam/DayZ-Expansion-Settings/tree/market/Traders