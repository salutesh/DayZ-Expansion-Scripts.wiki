Last updated the 21 th of June 2021 - [Return to the summary](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/%5BServer-Hosting%5D-Server-settings/)

***

### "MarketSystemEnabled"
Bool.
- 0 = Disbales Market module and will not be loaded on server start.
- 1 = Enables the Marke module and its systems.

### "LandSpawnPositions"
Array<vector>.
Spawn positions for land vehicle spawn zones on land vehicle traders.
Need to one or more vectors.

### "AirSpawnPositions"
Array<vector>.
Spawn positions for aircraft vehicle spawn zones on aricraft vehicle traders.

### "WaterSpawnPositions"
Array<vector>.
Spawn positions for water vehicle spawn zones on water vehicle traders.
Make sure the spawn positions are set so that the water vehicles can spawn on the water surface.

### "NetworkCategories"
Array<ref ExpansionMarketNetworkCategory>
This array contains all the market categories with there id.
Dont touch this setting as its automaticly generated from the market categories unless you added a new market categorie.
More information regarding to that can be found [ADD LINK HERE].

### "MarketMenuColors"
Config Class.
* "ColorMarketIcon": 
* "ColorFilterOptionsButton": 
* "ColorFilterOptionsIcon": 
* "ColorSearchFilterButton": 
* "ColorCategoryButton": 
* "ColorCategoryCollapseIcon": 
* "ColorItemButton": 
* "ColorItemInfoIcon": 
* "ColorItemInfoHasContainerItems": 
* "ColorItemInfoHasAttachments": 
* "ColorItemInfoHasBullets": 
* "ColorItemInfoIsAttachment": 
* "ColorItemInfoIsEquiped": 
* "ColorItemInfoAttachments": 