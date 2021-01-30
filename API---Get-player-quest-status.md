# Prerequisite
First, you have to get a `fr.skytasul.quests.players.PlayerAccount` instance for the player you want to get the status from. For this, use `fr.skytasul.quests.players.PlayersManager#getPlayerAccount(Player player)`.

Now, you will need to get the `fr.skytasul.quests.structure.Quest` instance of the quest you want to get the status of.

* If you know the ID of the quest, you can use `fr.skytasul.quests.api.QuestsAPI#getQuestFromID(int id)`.
* If you want a list of all available quests, use `QuestsAPI#getQuests()`.
* If you want a list of quests from a single Citizens NPC, use `QuestsAPI#getQuestsAssigneds(NPC npc)`.
* You can use `QuestsAPI#getQuestsStarteds(PlayerAccount account)`, `QuestsAPI#getQuestsUnstarted(PlayerAccount account)` and `QuestsAPI#getQuestsFinished(PlayerAccount account)` if you want lists of quests specific for a player.

# Getting status
WIP