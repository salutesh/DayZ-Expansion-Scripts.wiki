int ConfigVersion; 
//! Current config file verstion. NEVER CHANGE THIS!

int ID; 
//! Unique quest ID.

int Type; 
//! Quest type from ExpansionQuestType.

string Title; 
//! Quest title.

array<string> Descriptions; 
//! 0 - Description on getting quest | 1 - Description while quest is active | 2 - Description when take in quest.

string ObjectiveText; 
//! Short objective desctiption.

int PreQuest; 
//! Pre-Quest Quest ID.

int FollowUpQuest; 
//! Follow-up Quest ID.

int QuestGiverID; 
//! Unique quest NPC ID of the NPC that will head out the quest.

int QuestTurnInID; 
//! Unique quest NPC ID of the NPC that will turn-in the quest when completed.

bool IsAchivement; 
//! Quest is a achiment quest and gets added to new players when they join the server for the first time automatically.

bool Repeatable; 
//! Quest is a repeatable quest. Currently every player has a individual cooldown that resets at the exact same time when the timestamp is created. Might want to change that to a fixed reset time for every player.

bool IsDailyQuest; 
//! Quest is daylie quest and has a daylie reset. Currently every player has a individual cooldown that resets at the exact same time when the timestamp is created. Might want to change that to a fixed reset time for every player.

bool IsWeeklyQuest; 
//! Quest is a weekly quest and has a weekly cooldown.

bool CancelQuestOnPlayerDeath; 
//! Quest will be cancled if the quest player (or one of his group members when its a group quest) dies.

bool Autocomplete; 
//! Quest will be autocompleted when all quest ojectives are completed.

bool IsGroupQuest; 
//! Quest is a group quest.

bool IsBanditQuest; 
//! Quest for bandits only

bool IsHeroQuest; 
//! Quest for heros only

string ObjectSetFileName; 
//! File name of the .map file that will get loaded

ref array<ref ExpansionQuestObjectiveConfigBase> Objectives; 
//! Quest objectives that the player need to complete to get the quest rewards.

ref array<ref ExpansionQuestItemConfig> QuestItems; 
//! Quest items that the player will recive when starting the quest.

ref array<ref ExpansionQuestRewardConfig> Rewards; 
//! Quest rewards that the player will revice when turning in the quest and all objectives are completed.