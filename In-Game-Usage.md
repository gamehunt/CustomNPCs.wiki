# In-Game Usage

## Remote Admin commands
RA Commands require `npc.all` permission node

` npc create [nick = (EMPTY)] [role = 1(DClass)] [item_held = -1 (None)] [root_node = default_node.yml] `- Creates NPC. Arguments have the same meaning as in npc .yml file (See [Get Started](https://github.com/gamehunt/CustomNPCs/wiki/Get-started)) **This command is obsolete, I'll rework it later**

` npc clean ` - Kills all NPCs

` npc list ` - lists all NPCs

` npc remove <id>` - removes NPC with specified _id_ (You can get _id_ with npc_list)

` npc load <file>` - loads NPC from file

` npc save <id> <file>` - saves NPC with specified _id_ to file

` npc sav_mappings <file>` - save all npc's positions in the file

` npc load_mappings <file>` - loads all npc`s positions from the file

**WARNING! ALL NPCS WILL BE CLEANED ON ROUND END!**
**USE MAPPINGS UF U WANT MAKE THEM PERSISTENT**
## Console commands
These commands are used to talk with NPC

`.talk` or `.tlk` - starts talk

`.answ <answer>` or `.answer <answer>` - sends answer to NPC

`.end` - ends talk

`.lansw` or `.lsa` - gets available answers
