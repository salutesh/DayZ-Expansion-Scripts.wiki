`WORK IN PROGRESS - Please note that the content of this page may chage in the future and is not final!`

## Configuration Parameters:
### `"ConfigVersion"`
Integer.

Current config file verstion. NEVER CHANGE THIS!

### `"ID"`
Integer.

Unique quest ID.
Make sure this ID is different for every single quest.  

### `"Type"`
Integer.

Quest type from ExpansionQuestType enumeration.
Make sure the quest type is the same as the main objective type of the quest.
```
NONE = 1
TARGET = 2
TRAVEL = 3
COLLECT = 4
DELIVERY = 5
TREASUREHUNT = 6
AIPATROL = 7
AICAMP = 8
AIVIP = 9
ACTION = 10
```

### `"Title"`
String.

> Quest title.

### `"Descriptions"`
Array<String>.

Should have only max. 3 entries in the array!
Each index has its own use in the system.
```
0 - Description on getting quest.
1 - Description while quest is active.
2 - Description when take in quest.
```

### `"ObjectiveText"`
String.

Short objective desctiption text.

### `"PreQuest"`
Integer.

Pre-Quest Quest ID.
If this quest requires a other quest to be completed before it can be displayed/accepted add the quast ID of the quest that has to be completed here.

### `"FollowUpQuest"`
Integer.

Follow-up Quest ID.
If this quest has a follow quest you need to add the quest ID of the follow-up quest here so it will be automaticaly shared to the player when he completes the pre-quest.

### `"QuestGiverID"`
Integer.

Unique quest NPC ID from the quest NPC configuration of the NPC that will head out the quest.

### `"QuestTurnInID"`
Integer.

Unique quest NPC ID from the quest NPC configuration of the NPC that will turn-in the quest when completed.

### `"IsAchivement"`
Bolean.

Quest is a achiment quest and gets added to new players when they join the server for the first time automatically.

### `"Repeatable"`
Bolean.

Quest is a repeatable quest.

### `"IsDailyQuest"`
Bolean.

Quest is daylie quest and has a daylie reset.

### `"IsWeeklyQuest"`
Bolean.

Quest is a weekly quest and has a weekly cooldown.

### `"CancelQuestOnPlayerDeath"`
Bolean.

Quest will be cancled if the quest player (or one of his group members when its a group quest) dies.

### `"Autocomplete"`
Bolean.

Quest will be autocompleted when all quest ojectives are completed.

### `"IsGroupQuest"`
Bolean.

Quest is a group quest.

### `"IsBanditQuest"`
Bolean.

Quest for bandits only

### `"IsHeroQuest"`
Bolean.

Quest for heros only

### `"ObjectSetFileName"`
String.

File name of the .map file that will get loaded

### `"Objectives"`
Array<ExpansionQuestObjectiveConfigBase>.

Quest objectives that the player need to complete to get the quest rewards.
```json
{
    "ID": 1,
    "ObjectiveType": 2,
    "ObjectiveText": ""
}
```
* `"ID"`
Objective ID from the objective configuration.
* `"ObjectiveType"`
Objective Type from the objective configuration.
```
TARGET = 2
TRAVEL = 3
COLLECT = 4
DELIVERY = 5
TREASUREHUNT = 6
AIPATROL = 7
AICAMP = 8
AIVIP = 9
ACTION = 10
```
* `"ObjectiveText"`
Objective text.

### `"QuestItems"`
Array<ExpansionQuestItemConfig>.

Quest items that the player will recive when starting the quest. These items get deleted from the quest player/s when the quest is cancled/completed or the player logs out/server restarts. If the player reconnects the items get added back to the quest players as long as the quest is not completed.
```json
{
    "ClassName": "SledgeHammer",
    "Amount": 1
}
```
* `"ClassName"`
Class name of the quest item.
* `"Amount"`
How many units/items the player should get of the item.

### `"Rewards"`
Array<ExpansionQuestRewardConfig>.

Quest rewards that the player will revice when turning in the quest and all objectives are completed.
```json
{
    "ClassName": "TaloonBag_Blue",
    "Amount": 1
}
```
* `"ClassName"`
Class name of the reward item.
* `"Amount"`
How many units/items the player should get of the item.
* `"Humanity"`
Amount of humanity the player will get from this reward entry. Only used if the Hardline mod is loaded and the "UseHumanity" setting in the HardlineSettings.JSON is enabled.

### `"NeedToSelectReward"`
Boolean.

If enabled and there is multiple rewards for the quest in the Rewards array the player need to select one reward when he turns-in the quest from the given rewards.

### `"RewardsForGroupOwnerOnly"`
Boolean.

If enabled and the quest is a group quest only the group owner (quest owner) will recive the rewards added to the Rewards array.

### `"HumanityReward"`
Integer.

Only used if the Expansion-Hardline mod is loaded next to the quest mod!
Humanity reward the quest players will recive on quest completion. 
Can be a positive or negative value!

***
Example configuration JSON file:
```json
{
    "ConfigVersion": 1,
    "ID": 1,
    "Type": 5,
    "Title": "A dirty rats job",
    "Descriptions": [
        "Shit man who are you? %1 is your name? Oh shit i thought we'd already dealt with all of you. ** (He stares at you for a moment and then beginns to smile) ** Ah nevermind...today is your lucky day my friend! If you do me a little favor, I'll make sure you get off this island as soon as possible. I swear on my mother's beard! All you have to do is take this NOTE here to my useless colleague Steve and have him read it and then he will give something to you. Bring it to me! You find Steve in the little village down the street in the north west. Make sure he reads the note and dont come back with empty hands!",
        "I thought i made clear what you need to do?! Go to Steve now and don't come back with empty Hands!",
        "Look at that... an other little bambie in the forests of death..."
    ],
    "ObjectiveText": "Deliver the Note and talk to Steve.",
    "PreQuest": -1,
    "FollowUpQuest": 2,
    "QuestGiverID": 1,
    "QuestTurnInID": 2,
    "IsAchivement": 0,
    "Repeatable": 0,
    "IsDailyQuest": 0,
    "IsWeeklyQuest": 0,
    "CancelQuestOnPlayerDeath": 0,
    "Autocomplete": 0,
    "IsGroupQuest": 0,
    "IsBanditQuest": 0,
    "IsHeroQuest": 0,
    "ObjectSetFileName": "",
    "QuestClassName": "",
    "Objectives": [
        {
            "ID": 1,
            "ObjectiveType": 5,
            "ObjectiveText": ""
        }
    ],
    "QuestItems": [],
    "Rewards": [],
    "NeedToSelectReward": 0
}
```
***
# Special Quest Configurations:
There is certain different quest configurations that change the behavior or handling of the quest with different results.

### Auto-Start Quest
A Auto-start quest will get added to the player on first server connection.

Need to have the following parameter values to work as intended:
```c
"PreQuest": -1, //! Make sure the quest has no pre-quest!
"QuestGiverID": -1, //! Make sure the quest has no quest giver ID!
"IsAchivement": 0, //! Make sure the quest is not flagged as achivement quest!
"IsGroupQuest": 0, //! Make sure the quest is not flagged as group quest!
```

### Achievement Quest
A Achievement quest will get added to the player on first server connection but the difference here is that the player will never be notified about this quest except from when he complets the quest (all quest objectives completed).

Need to have the following parameter values to work as intended:
```c
"PreQuest": -1, //! Make sure the quest has no pre-quest!
"QuestGiverID": -1, //! Make sure the quest has no quest giver ID!
"IsAchivement": 1, //! Make sure the quest is not flagged as achivement quest!
"Autocomplete": 1, //! Make sure the quest is auto-completed when all quest objectives are completed!
"IsGroupQuest": 0, //! Make sure the quest is not flagged as group quest!
```

### Daily Quest
Daily quests can be completed once per day and then get set on a cooldown until the servers daily quest reset happens on the next day.
The servers daily reset time is controlled by the quest settings [LINK TO SETTING].
Need to have the following parameter values to work as intended:
```c
"Repeatable": 1, //! Make sure the quest is repeatable!
"IsDailyQuest": 1,
"IsWeeklyQuest": 0, //! Make sure its only a daily or weekly quest!
```

### Weekly Quest
Weekly quests can be completed once per week and then get set on a cooldown until the servers weekly quest reset happens on the next week.
The servers weekly reset time and day is controlled by the quest settings [LINK TO SETTING].
Need to have the following parameter values to work as intended:
```c
"Repeatable": 1, //! Make sure the quest is repeatable!
"IsDailyQuest": 0, //! Make sure its only a daily or weekly quest!
"IsWeeklyQuest": 1,
```