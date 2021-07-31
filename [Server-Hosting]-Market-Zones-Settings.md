Last updated the 22th of June 2021 - [Return to the summary](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/%5BServer-Hosting%5D-Server-settings/)

***

### "m_Version"
Integer.

Contains the current setting version number, never change this value unless you know what you are doing.

### "m_FileName"
String.

Contains the .json file name of the market zone setting file, always has to be the same as the file name.

### "m_ZoneName"
String.

Market zone name, can be what ever you want.

### "m_DisplayName"
String.

Market zone display name, can be what ever you want. So far this gets displayed no where.

### "Position"
Vector.

Center vector position of the market zone in the work.
This will be used to define and calculate the trader zone in the world.

### "Radius"
Float.

Radius of the market zone.
This will be used to defiine and set the size of the trader zone in the world.

### "PricePercent"
Float.

This controlls the buy price for all market item in only this zone.
By default this value is on 100.0 so 100% of the buy price of an market item.

### "Stock"
Map<String, Integer>.

This map contains all the items that can be purchased in this market zone and contains the current stock of the item.
You can set a default stock for each item or set them to 0 for a empty stock.

# Raw files

https://github.com/ExpansionModTeam/DayZ-Expansion-Settings/tree/market/TraderZones