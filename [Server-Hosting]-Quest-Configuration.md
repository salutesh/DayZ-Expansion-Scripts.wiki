### `"ConfigVersion"`
Integer
//! Current config file verstion. NEVER CHANGE THIS!

### `"ID"`
Integer
//! Unique quest ID.

### `"Type"`
Integer
//! Quest type from ExpansionQuestType.

### `"Title"`
String
//! Quest title.

### `"Descriptions"`
Array<String>
//! 0 - Description on getting quest | 1 - Description while quest is active | 2 - Description when take in quest.

### `"ObjectiveText"`
String
//! Short objective desctiption.

### `"PreQuest"`
Integer
//! Pre-Quest Quest ID.

### `"FollowUpQuest"`
Integer 
//! Follow-up Quest ID.

### `"QuestGiverID"`
Integer
//! Unique quest NPC ID of the NPC that will head out the quest.

### `"QuestTurnInID"`
Integer
//! Unique quest NPC ID of the NPC that will turn-in the quest when completed.

### `"IsAchivement"`
Bolean
//! Quest is a achiment quest and gets added to new players when they join the server for the first time automatically.

### `"Repeatable"`
Bolean
//! Quest is a repeatable quest. Currently every player has a individual cooldown that resets at the exact same time when the timestamp is created. Might want to change that to a fixed reset time for every player.

### `"IsDailyQuest"`
Bolean
//! Quest is daylie quest and has a daylie reset. Currently every player has a individual cooldown that resets at the exact same time when the timestamp is created. Might want to change that to a fixed reset time for every player.

### `"IsWeeklyQuest"`
Bolean
//! Quest is a weekly quest and has a weekly cooldown.

### `"CancelQuestOnPlayerDeath"`
Bolean 
//! Quest will be cancled if the quest player (or one of his group members when its a group quest) dies.

### `"Autocomplete"`
Bolean
//! Quest will be autocompleted when all quest ojectives are completed.

### `"IsGroupQuest"`
Bolean
//! Quest is a group quest.

### `"IsBanditQuest"`
Bolean
//! Quest for bandits only

### `"IsHeroQuest"`
Bolean
//! Quest for heros only

### `"ObjectSetFileName"`
String
//! File name of the .map file that will get loaded

### `"Objectives"`
Array<ExpansionQuestObjectiveConfigBase>
//! Quest objectives that the player need to complete to get the quest rewards.

### `"QuestItems"`
Array<ExpansionQuestItemConfig>
//! Quest items that the player will recive when starting the quest.

### `"Rewards"`
Array<ExpansionQuestRewardConfig>
//! Quest rewards that the player will revice when turning in the quest and all objectives are completed.