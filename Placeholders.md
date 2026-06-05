The plugin has an internal placeholders system.

Those placeholders may be used in stage description messages, in most in-game messages, in quest description...  
Most of them are **contextual**: it means for instance that the stage placeholders are only available in the context of a stage description (shown in scoreboard, in GUI...).

> [!WARNING]
> This list is not yet exhaustive

## Placeholders format
All placeholders are usable with the `{key}` format, where `key` is the placeholder itself. To say it literally, you have to write the placeholder enclosed in curly braces.

***

# Quest placeholders
* `quest`: name and id of the quest, in format `name (#id)`
* `quest_name`
* `quest_id`
* `quest_description`: description of the quest, or nothing if not defined

# NPC placeholders
* `npc_name`
* `npc_id`

# Stages placeholders
## _Shared between Stages_
* _all placeholders from Quest_
* `stage_type`
* `stage_rewards`: amount of rewards of the stage
* `stage_requirements`: amount of requirements of the stage

## _Shared between Entity stages_
* _all placeholders from Stages_
* `mobs`: preformatted information about the entities, following the `stage description.item formats` section in `config.yml`
* `mobs_remaining`: amount of mobs remaining for the action
* `mobs_done`: amount of mobs for which the action have already been done
* `mobs_total`: total amount of mobs for the action
* `mobs_percentage`: percentage of mobs done / total mobs
* `mobs_name`: name of the mobs for the action

## _Shared between stages with multiple `<object_type>`_
* _all placeholders from Stages_
* `<object_type>`: preformatted information about the objects, following the `stage description.item formats` section in config.yml
* `<object_type>_remaining|done|total|percentage|name`: informations about the objects, see "Entity stage"
* `<object_type>_<id>_remaining|done|total|percentage|name`: informations about the `id`-th object, see "Entity stage"

## "Breed animals" stage
* _all placeholders from Entity stages_

## "Tame animals" stage
* _all placeholders from Entity stages_

## "Bring items to NPC" stage
* _all placeholders from "Talk to NPC" stage_
* `items`: formatted list of items, following the `stage description` section in `config.yml`

## "Fill buckets" stage
* _all placeholders from Stages_
* `bucket_type`: name of the bucket to fill
* `buckets`, `buckets_remaining|done|total|percentage|name`: informations about the buckets, see "Entity stage"

## "Write in chat" stage
* _all placeholders from Stages_
* `text`: text to write in the chat

## "Craft items" stage
* _all placeholders from Stages_
* `items`, `items_remaining|done|total|percentage|name`: informations about the items to craft, see "Entity stage"

## "Deal damage" stage
* _all placeholders from Stages_
* `damage_remaining|done|total|percentage`: informations about the damage, see "Entity stage"
* `target_mobs`: list of mobs applicable for this stage

## "Kill mobs" stage
* _all placeholders from [Stages with multiple `mobs`](#shared-between-stages-with-multiple-object_type)_

## "Break blocks" stage
* _all placeholders from [Stages with multiple `blocks`](#shared-between-stages-with-multiple-object_type)_

## "Place blocks" stage
* _all placeholders from [Stages with multiple `blocks`](#shared-between-stages-with-multiple-object_type)_

## "Melt items" stage
* _all placeholders from [Stages with multiple `items`](#shared-between-stages-with-multiple-object_type)_

## "Fish items" stage
* _all placeholders from [Stages with multiple `items`](#shared-between-stages-with-multiple-object_type)_

## "Consume/eat/drink items" stage
* _all placeholders from [Stages with multiple `items`](#shared-between-stages-with-multiple-object_type)_

## "Enchant items" stage
* _all placeholders from [Stages with multiple `items`](#shared-between-stages-with-multiple-object_type)_

## "Play some time" stage
* `time_remaining_human`: a human-readable string of the time left (e.g. "2 hours and 3 minutes")
* `time_remaining|done|total|percentage`: information about the time in milliseconds, see "Entity stage"

<!--- Todo continue --->

## "Talk to NPC" stage
* _all placeholders from Stages_
* _all placeholders from NPC_
* `dialog_npc_name`: name of the NPC. Either the real NPC's name, or the custom one if set in the dialog editor.
