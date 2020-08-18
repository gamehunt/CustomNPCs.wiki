# In-Game Usage

## Remote Admin commands
RA Commands require `npc.all` permission node

` npc_create [nick = (EMPTY)] [role = 1(DClass)] [item_held = -1 (None)] [root_node = default_node.yml] `- Creates NPC. Arguments have the same meaning as in npc .yml file (See [Get Started](https://github.com/gamehunt/CustomNPCs/wiki/Get-started))

` npc_clean ` - Kills all NPCs

` npc_list ` - lists all NPCs

` npc_remove <id>` - removes NPC with specified _id_ (You can get _id_ with npc_list)

` npc_load <file>` - loads NPC from file

` npc_save <id> <file>` - saves NPC with specified _id_ to file

**WARNING! ALL NPCS WILL BE CLEANED ON ROUND END!**

**Also all NPCs are currently immortal. You can remove them only with** `npc_remove` **or** `npc_clean`

## Console commands
These commands are used to talk with NPC

`.talk` - starts talk

`.answ <answer>` - sends answer to NPC

