Last updated the 22th of June 2021 - [Return to the summary](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/%5BServer-Hosting%5D-Server-settings/)

***

### "MarketSystemEnabled"
Bool.  

- 0 = Disbales Market module and will not be loaded on server start.
- 1 = Enables the Marke module and its systems.

### "LandSpawnPositions"
Array [ref ExpansionMarketSpawnPosition].

Spawn positions and direction for land vehicle spawn zones for land vehicle traders.
Need to have at least one entry in a radius of 120m to the related vehicle trader.

### "AirSpawnPositions"
Array [ref ExpansionMarketSpawnPosition].

Spawn positions and direction for land vehicle spawn zones for land arcraft vehicle traders.
Need to have at least one entry in a radius of 120m to the related vehicle trader.

### "WaterSpawnPositions"
Array [ref ExpansionMarketSpawnPosition].

Spawn positions and direction for land vehicle spawn zones for land water vehicle traders.
Need to have at least one entry in a radius of 120m to the related vehicle trader.

### "NetworkCategories"
Array [ref ExpansionMarketNetworkCategory].

This array contains all the market categories with there names and IDs.
Dont touch this setting as its automaticly generated from the market categories unless you added a new market categorie to the settings.
More information regarding to that can be found here:**[PLACEHOLDER]**.

### "MarketMenuColors"
Config Class.  

This configuration class controlls the color for certain UI elements in the market menu, if you would like to customize the style of the menu
you can do that by changing the color integer values in this section.

* "BaseColorVignette": **Vignette background color of the menu**
* "BaseColorHeaders": **Color for all the header elements**
* "BaseColorLabels": **Color for all the label backgrounds**
* "BaseColorTexts": **Color for all text elements within the menu**
* "BaseColorInfoSectionBackground": **Background color for the item info section**
* "BaseColorTooltipsCorners": **Color of the tooltip elements corners**
* "BaseColorTooltipsSeperatorLine": **Color of the tooltip element seperator line**
* "BaseColorTooltipsBackground": **Color of the tooltip element background**
* "ColorDecreaseQuantityButton": **Decrease quantity button color**
* "ColorSetQuantityButton": **Set quantity button color**
* "ColorIncreaseQuantityButton": **Increase quantity button color**
* "ColorSellPanel": **Sell panel background color**
* "ColorSellButton": **Sell button color**
* "ColorBuyPanel": **Buy panel background color**
* "ColorBuyButton": **Buy button color**
* "ColorMarketIcon": **Controlls main market trader icon color. The icon gets displayed next to the trader type name on the upper left corner.**
* "ColorFilterOptionsButton": **Hover color when hovering over the weapon filter button (if visible)**
* "ColorFilterOptionsIcon": **Icon color of the weapon filter button.**
* "ColorSearchFilterButton": **Search filter button color when hovering over it.**
* "ColorCategoryButton": **Button color for the market categorie buttons when hovering over it.**
* "ColorCategoryCollapseIcon": **Icon color of the market category arrow icon when the category is collapsed.**
* "ColorItemButton": **Market item entry button color when hovering over the element**
* "ColorItemInfoIcon":  **Icon color of the info icon that get displayed on a item entry when it has a special condition**
* "ColorItemInfoHasContainerItems": **Info text color for the text that get displayed in the item info tooltip when the item has other items in its container.**
* "ColorItemInfoHasAttachments": **Info text color for the text that get displayed in the item info tooltip when the item has attachments.
* "ColorItemInfoHasBullets": **Info text color for the text that get displayed in the item info tooltip when the item is a magazine and has bullets in it.**
* "ColorItemInfoIsAttachment": **Info text color for the text that get displayed in the item info tooltip when the item attached to an other item.**
* "ColorItemInfoIsEquiped": **Info text color for the text that get displayed in the item info tooltip when the item is on inventory slot.**
* "ColorItemInfoAttachments": **Info text color for the text that get displayed in the detailed item view tooltip when the item has default attachment items that can be buyed.**
* "ColorToggleCategoriesText": **Toggle categories button text color**
* "ColorCategoryCorners": **Category element corners color**
* "ColorCategoryBackground": **Category element backround color**

You can use this site to create the color integer for these settings: https://argb-int-calculator.netlify.app/

### "MarketAmmoBoxes"
Config Class.  

This configuration class is nessesary so the weapon ammo filters can work properly.
If you would like to add a new custom ammo type with its ammo box to the market weapon filter system then you need to add the
ammo class name and the fitting ammo box class name that goes with that ammo so the filter also displays the ammo box of that ammo type if the filter is applyed and the players weapon can chamber that ammo.

### "CurrencyIcon":
String.

Path to the icon that will be used as the currecy icon withn the menu.

(Default: "DayZExpansion/Market/GUI/icons/coinstack2_64x64.edds")

### "ATMSystemEnabled"
Bool.  

- 0 = Disbales ATM lockers and will not be accessible.
- 1 = Enables the ATM lockers.

### "MaxDepositMoney"
Integer.  

Max amount of money the players can deposit in the ATM Locker.

### "DefaultDepositMoney"
Integer.

Default money the player will get added to his ATM account when he joins the server for the first time and the atm file for this player is getting created.

### "ATMPlayerTransferEnabled"
Bool.

- 0 = Disbales ATM player to player money transfer feature and will not be accessible in the ATM menu.
- 1 = Enables the ATM player to player money transfer feature.

### "ATMPartyLockerEnabled"
Bool.

- 0 = Disbales ATM party money account/deposit feature and will not be accessible in the ATM menu.
- 1 = Enables the ATM party money account/deposit feature.

### "MaxPartyDepositMoney"
Integer.  

Max amount of money the players can deposit in the ATM party account/deposit.

### "SellPricePercent"
Float.

Controlls the sell price difference of all market items.
By default this value is 75.0 so 75% of the buy price.

# Raw file

https://github.com/ExpansionModTeam/DayZ-Expansion-Settings/blob/market/MarketSettings.json