[Return to the overview "The Market System"](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/%5BServer-Hosting%5D-The-Market-System)

***

In this guide, we will explain you what is needed to be changed to make a item stock static and how to make all your items stock static using the software Visual Studio Code. Please note, this is also possible with Notepad++, SublimeText and many other text editors, however we will show you only with Visual Studio Code in this Guide.

## 0) Where are my market items configured at ?

In your `ServerProfile (SC or Instance)/ExpansionMod/Market` folder. Each files are categories of items. For more information about what are this files for and what each lines mean. Please read the information provided at [[Server Hosting] Adding a new Item to the market](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/%5BServer-Hosting%5D-Adding-a-new-Item-to-the-market)

## 1) How to make a item have a Static Stock ?

Make sure this two lines have the same number:
```json
"MaxStockThreshold": 1,
"MinStockThreshold": 1,
```

## 2) How to make all the items have a Static Stock ?

With **Visual Studio Code**, open the **Market** folder (you can also drag and drop the folder on the editor). Then on the bar on the left, click on the Search Icon and copy paste this lines inside Search and Replace as shown in this picture.

![Search and Replace](https://i.imgur.com/s9laiEu.png)

Search
```
"MaxStockThreshold": (.*),
            "MinStockThreshold": (.*),
```

Replace
```
"MaxStockThreshold": 1,
            "MinStockThreshold": 1,
```

Also make sure to click on the Asterix as highlighted in the previous picture. Now click on "Replace All" and all your items from all your files should now be static !