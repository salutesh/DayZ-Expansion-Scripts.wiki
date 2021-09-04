Last updated the 4th of September 2021 - [Return to the summary](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/%5BServer-Hosting%5D-Server-settings/)

***

### `"m_Version"`
Integer.

Contains the current setting version number, **never** change this value unless you _really_ know what you are doing as it's used internally for automatic conversion of old settings whenever we change something.

### `"PlayerLocationNotifier"`
Bool.

- 0 = The player will not get any notifications telling him where he is and what time is it.
- 1 = The player will get a dayz mod styled notification with the town name and time and date.

![Player Location Notifier](https://i.imgur.com/oRrvBRE.png)

### `"EnableGlobalChat"`
Bool.

- 0 = The global chat (blue chat) will be disabled.
- 1 = It will enable the global chat. The global chat allow players to talk to anyone from anywhere on the map.

### `"EnablePartyChat"`
Bool.

- 0 = The party chat (green chat) will be disabled.
- 1 = It will enable the party chat. The party chat allow players to talk to anyone in their group from anyone on the map.

### `"EnableTransportChat"`
Bool.

- 0 = The transport chat (yellow chat) will be disabled.
- 1 = It will enable the transport chat. The transport chat allow players to talk to anyone inside the same vehicle than you.

### `"DisableShootToUnlock"`
Bool.

- 0 = Players can shoot at locked building doors to brute force the door and unlock it.
- 1 = Players can't shoot at a locked building door and will need a lockpick to unlock the door of the building.

### `"EnableGravecross"`
Bool.

- 0 = Gravecross will be disabled. The dead player inventory will stay on him.
- 1 = Gravecross will be enabled. When a player will die a Gravecross will spawn on him with all his stuff in it. This is usualy used to prevent body despawn between restarts.

### `"GravecrossDeleteBody"`
Bool. Only work if "EnableGravecross" is enabled.

- 0 = If you still want the deadbody next to the Gravecross because you want your players to skin deadplayers.
- 1 = This will delete the body of the dead player. Why use this ? To only have the Gravecross and not have a naked deadbody next to it.

### `"GravecrossTimeThreshold"`
Integrer. Only work if "EnableGravecross" is enabled. How long the Gravecross will stay before it despawn.

### `"UseCustomMappingModule"`
Bool. **WARNING** custom mapping have a big impact on server and player performance.

- 0 = The expansion custom mapping will be disabled, this will not disable custom interiors or ivy.
- 1 = The expansion custom mapping will be enabled, roadblocks, forests, new buildings and more detailed roads will be added. Currently, only ChernarusPlus have custom mapping.

### `"Mapping"`
Array. List all the locations with custom mapping made by the mod Expansion. If you want to remove a location, just remove the line !

### `"ObjectsToDelete"`
Array. You can indicate the position and the name of a specific mapped object to be removed. This action can be done to multiple objects.

### `"BuildingInteriors"`
Bool. Have a huge impact on server and player performance !

- 0 = Interiors won't be filled with new props.
- 1 = Interiors will be more detailled.

### `"Interiors"`
Array. The list of buildings classnames allowed to spawn custom interiors. If you don't want a specific building to spawn custom interiors, just remove his classname from the list.

### `"BuildingIvys"`
Bool. Only work for ChernarusPlus !

- 0 = No custom ivies will be added to the map
- 1 = Custom Ivies in specific locations will be added to the map.

### `"EnableLamps"`
Integrer.

- 0 = Disabled - The streets lights are off;
- 1 = Generators - Currently unused. Would require you to fix a generator to make street lights work. - **CURRENTLY DOESNT WORK**
- 2 = Always On - Street lights are emitting lights but some of them will stay off intentionnaly.
- 3 = Always On (Everywhere) - Force every lights to be turned on;

### `"EnableGenerators"` - **CURRENTLY DOESNT WORK**
Bool. Currently unused 

- 0 = No generators will be spawned inside the towns and villages.
- 1 = Will spawn in towns and villages generators for the mode 1 for "EnableLamps".

### `"EnableLighthouses"`
Bool.

- 0 = the lighthouses won't emit a light beam.
- 1 = turns on the light of every lighthouses of the map.

### `"EnableHUDNightvisionOverlay"`
Bool.

- 0 = Use the NVG vanilla overlay (in short a green screen)
- 1 = Add a immersive NVG overlay

### `"DisableMagicCrosshair"`
Bool. 

- 0 = Will use the current DayZ vanilla aiming system.
- 1 = enable DayZ Alpha style for the cursor. This setting is needed for the laser sight attachement to be accurate.

### `"EnablePlayerTags"`
Bool.

- 0 = This feature will be disabled. If you are a RolePlay server you might want to turn this off.
- 1 = When looking at a player, a "player tag" will be visible. This player tag concist of a icon and the name of the player.

### `"PlayerTagViewRange"`
Integrer. The distance requiried to see the player tag. The value is in meters, in other words 5 is 5 meters.

### `"EnableAutoRun"`
Bool.

- 0 = This feature will be turned off.
- 1 = Allow the player to use the autorun feature. It will still work when they will be in their inventory.
  - SHIFT + Z = Auto Sprint
  - CTRL + Z = Auto Walk
  - Z = Auto Jog

### `"UnlimitedStamina"`
Bool.

- 0 = Vanilla stamina
- 1 = The stamina will be unlimited but still balanced (aiming, heavy attacks and so on).

### `"UseDeathScreen"`
Bool.

- 0 = Deathscreen will be a blackscreen as usual. Vanilla way
- 1 = Add back the old school deathscreen (with the bloody hand).

### `"UseDeathScreenStatistics"`
Bool.

- 0 = You won't be able to know your stats when dead like in vanilla.
- 1 = When dead you will be able to know your personal stats.

### `"UseNewsFeedInGameMenu"`
Bool.

- 0 = The news feed in the pause menu will be removed
- 1 = The news feed in the pause menu will be enabled

### `"SystemChatColor"`
Integrer. Chat color of the System side chat

### `"AdminChatColor"`
Integrer. Chat color of the System admin chat

### `"GlobalChatColor"`
Integrer. Chat color of the System global chat

### `"DirectChatColor"`
Integrer. Chat color of the System direct (local) chat

### `"PartyChatColor"`
Integrer. Chat color of the System party chat

### `"TransmitterChatColor"`
Integrer. Chat color of the System Transmitter (PE announcer) chat

Use [this website to generate the color](https://argb-int-calculator.netlify.app/) you want!

Enter the RGBA values and then click on the button "ARGB → int" to generate the color code you will need.

- R: Red
- G: Green
- B: Blue
- A: Opacity from 0 (can't be seen) to 255 (very visible, opaque)

You can use [this website to generate the RGBA color](https://htmlcolors.com/rgba-color), however watch out this website generate the A value from 0 to 1 instead of 255 !

# Raw file

https://github.com/ExpansionModTeam/DayZ-Expansion-Settings/blob/master/Settings/GeneralSettings.json