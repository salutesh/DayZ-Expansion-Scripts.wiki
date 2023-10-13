The following methods can be used in your missions init.c to fire custom-coded events in different quest event scenarios.

```c
class CustomMission: MissionServer
{
#ifdef EXPANSIONMODQUESTS
	override void Expansion_OnQuestPlayerInit(ExpansionQuestPersistentData playerQuestData, PlayerIdentity identity) {}

	override bool Expansion_CanStartQuest(ExpansionQuestConfig questConfig, PlayerIdentity identity)
	{
		bool condition = super.Expansion_CanStartQuest(questConfig, identity);
		return condition;
	}

	override bool Expansion_CanCompleteQuest(ExpansionQuest quest, PlayerIdentity identity) {}

	override void Expansion_OnQuestStart(ExpansionQuest quest) {}
	override void Expansion_OnQuestContinue(ExpansionQuest quest) {}
	override void Expansion_OnObjectiveTimeLimitReached(ExpansionQuestObjectiveEventBase objectiveEventBase) {}
	override void Expansion_OnQuestCancel(ExpansionQuest quest) {}
	override void Expansion_OnQuestObjectivesComplete(ExpansionQuest quest) {}
	override void Expansion_OnQuestObjectivesIncomplete(ExpansionQuest quest) {}
	override void Expansion_OnQuestCompletion(ExpansionQuest quest)
        {
		super.Expansion_OnQuestCompletion(quest);
        }
#endif
};
```