**Welcome to the *Commands* wiki page**

# Commands

There is only _one_ command : **/quests**

And its arguments are :

| Name             | Syntax | Description                                             |
|------------------|--------|---------------------------------------------------------|
| create           |        | Open the Quest Create editor                            |
| edit             | id*    | Open the Quest Edit editor                              |
| remove           | id*    | Remove a quest                                          |
| reload           |        | Reload configuration and datas (highly not recommended) |
| version          |        | Show plugin version                                     |
| save             |        | Do a manual save of datas                               |
| finishAll        |        | Finish all quests in progress                           |
| seePlayer        | player | See datas of player                                     |
| resetPlayer      | player | Remove all datas of player                              |
| resetPlayerQuest | player [id*] | Remove datas for a single quest of player               |
| start | player [id*] | Start manually a quest for a player               |
| list             |        | List all quests                                         |
|                  |        |                                                         |
|    _**nothing**_        |        | Open the quests menu (list of quests in progress, etc.) |

***_If ID not specified, you will have to click on the NPC starter_**

# Permissions

**Permissions of BeautyQuests are pretty simple :**
* _beautyquests.*_ : Give access to BeautyQuests whole (operators)
* _beautyquests.start_ : Allow players to start quests (players)
* _beautyquests.seeId_ : Allow players to see quests' IDs in the main GUI (operators)
* _beautyquests.command_ : Give access to the command, but not the parameters (players)
* _beautyquests.command.*_ : Give access to the command whole (operators)
* _beautyquests.command.**X**_ : Give access to the command /quests **X** (create, edit, remove...)​

# Using placeholders

If you want to use placeholders in messages, you have to write them upper case, e.g. "{PLAYER}".