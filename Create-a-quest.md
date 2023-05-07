# Create a quest

## Opening the GUI
First, use the command `/quest create` and then the quest creation GUI will appear.

The first thing we are going to do is **add a step**.

> You might want to see an article called ["Step types"](https://github.com/SkytAsul/BeautyQuests/wiki/Quest-types).

![Create new quest](https://user-images.githubusercontent.com/79107714/236684560-909bff3c-0651-4402-b82a-74e7029129e6.png)

## Creating a step/stage (1st example)

For this example, we'll chose **Kill Mobs**

A new GUI will pop up. Here we can chose which mobs do we want the player to kill.

![gui kill mobs empty](https://user-images.githubusercontent.com/79107714/236685455-35ce332b-9690-41b2-a2a6-1f53cf4e27e4.png)

Click on the first square. After that, you will see a new gui to select a mob type.

You can choose if you u want to select entity type (spawn egg) or select a NPC (stick).

![chose if you want npc or mob to kill gui](https://user-images.githubusercontent.com/79107714/236685610-c674027a-8aeb-4261-b4a9-382dd32de8a4.png)

We are going to choose "Select entity type".

Now we can select the mob that we want. Let's choose a cow.

![choose mob](https://user-images.githubusercontent.com/79107714/236685707-5f07f36f-235c-4b32-82a6-1e04e2b19311.png)

After that, we'll see the old GUI. Here, if we hover with the mouse over the cow spawn egg, we can change the mob count (left click), the mob name (shift+left click) and delete it (right click).

![cow info](https://user-images.githubusercontent.com/79107714/236685847-582bd106-2e99-4726-8277-cbe9a9207846.png)

Let's left click and change the amount to 5. Left click on the cow spawn egg, then type in chat the amount (5).

![cow amount](https://user-images.githubusercontent.com/79107714/236685965-ad3a4bc0-d711-4868-bc80-593067ccc15a.png)

Now let's validate (left click on the diamond)!

![validate](https://user-images.githubusercontent.com/79107714/236686028-38c48c3f-5b53-4255-bf0f-efa8ef2e4c4b.png)

## Modifying

Now we came back to the first GUI. Here we've created a step. We can:
* Remove the step (barrier)
* Edit the end rewards for the specific step/stage (baked potato)
* Edit the description of the step/stage (oak sign)
* Edit the starting message of the step/stage (feather)
* Edit the validation req. for the step/stage (nether star)
> The things that I mentioned above are **universal** (you will find them no matter the step/stage type. The ones that are below this message are **only for this step type**:
* Needs to be killed with projectile
* Edit mobs to kill (stone sword)

![our step edit](https://user-images.githubusercontent.com/79107714/236686691-d6886784-9699-4b61-b26b-62b3bbeedf39.png)

## Creating a step/stage (2nd example)

Now, let's create another step/stage. This time a "break blocks" step.

So click on the slime ball, then choose "break blocks" (wooden pickaxe).

Now you see the "select blocks GUI".

![select blocks gui](https://user-images.githubusercontent.com/79107714/236687015-692d6927-f765-4bc0-8fa3-76544aaafc94.png)

Left click on the first red stained glass block. You will see a new GUI.

![choose block](https://user-images.githubusercontent.com/79107714/236687094-ca15299a-f2ce-4f1c-9c43-831de05a8711.png)

Left click on the stone block, then type in chat what block you would like to use for this step. Let's say obsidian.

![obsidian chat](https://user-images.githubusercontent.com/79107714/236687171-6538f63a-3cd0-4a30-8d28-97a65b10b8e4.png)

Change the amount by left clicking the redstone dust. Type in chat how many blocks do you want them to break. Let's say 2.

![amount chat](https://user-images.githubusercontent.com/79107714/236687254-4a689059-6ee1-4194-b735-2dc36c78afb0.png)

Now left click on the diamond to validate. Then click validate again. You will see this:

![2ndstep](https://user-images.githubusercontent.com/79107714/236687337-cdc2863d-39c6-4ef8-9ddc-d06c1880a277.png)

We'll just click on the diamond at the bottom "validate".

## Last quest details

Almost done! First, we have to name the quest. Left click on the name tag, then type in chat the name of the quest.

![quest name](https://user-images.githubusercontent.com/79107714/236687499-ecb9dc4b-257e-4d41-a80b-24bb0977715f.png)

You can add a description by clicking the sign. Type in chat `add `, then the name of your quest. (`add` is adding a new line to the description) After you finished, type `close`.

Then, edit the quest material. Inside of the /quests menu, what kind of item do you want players to see. Left click on the book, then type in chat the item.

### FLAGS

Flags are a really important part of your quest. Flags are those gray things. Here's a list of flags:
* Don't count quest limit

If enabled, the quest will be startable even if the player has reached its maximum amount of started quests.

* Hide when requirements not met

If enabled, the quest will not be displayed in the Quests Menu when the requirements are not met.

* Startable from GUI

Allows the player to start the quest from the Quests Menu.

* Fail on death

Will the quest be cancelled when the player dies?

* Cancellable by player

Allows the player to cancel the quest through its Quests Menu

* Enable scoreboard

If disabled, the quest will not be tracked through the scoreboard.

* Hide menu and dynmap

If enabled, the quest will not be displayed on the dynmap nor in the Quests Menu.

* Start automatically on first join

If enabled, the quest will be started automatically when the player joins the server for the first time.

* Toggle repeatable

Can the quest be done several times?

* Restart timer (clock)
Time before the player can start the quest again.

Now, you can add requirements. (going to be explained soon)

Start rewards are the actions that are performed when the quest starts.

Next, we have "Edit start message". You can edit this, but it might be better to just leave it as default.

Next, we have "NPC Starter". There you can select to create or choose an existing NPC who players can click on to start the quest. You need a NPC plugin for this step. I personally use ZNPCS as it's free, but for a better experience, you might want to choose Citizens.

You can also edit the start message, but you can check that out for yourself.

To the bottom-right corner, you will have 4 options. We'll focus on the "END REWARDS" one. That is the option to add rewards after the full quest is completed.

Now let's click on "Validate".

## CONGRATS

You've reached the end of the article. I really hope this helped you. I am wishing you good luck on your quest-creation journey. To try out the quest, click on the NPC that you selected (if you did) or just use the /quests menu to start the quest. 

### Author of this post:
[![image](https://user-images.githubusercontent.com/79107714/236690518-a59ea77f-ebea-4e1a-8b8a-2642be79b82a.png)](https://wigglycornet.com)

