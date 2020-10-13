## AIFindPlayerTarget

Sets `Player` target for the next AI targets

Arguments:

`range` - range of search

`role_whitelist` - comma-separated allowed role names Ex.: `ClassD,Scientist`

`role_blacklist` - comma-separated disallowed role names Ex.: `Tutorial,Spectator`

`allow_self_select` - if true, NPC can target itself

`filter` - if it equals to `scp939`, search will ignore silent players

## AIFollowTarget

Follows selected `Player target`

## AINavigateToRoom

Navigates NPC to specified room

Arguments:

`room` - room id or `random` for random room

`safe` - if `true`, NPC will try to avoid LCZ after round time exceeds 10 minutes

## AIShootTarget

Shoots to specified `Player target` (works only if NPC has a weapon in the inventory) 

**Currently NPCs shoot with 100% precision and do only headshots. It'll be configurable soon**

## AIFindItemTarget

Find and pick up item

`range` - search range

`type` - `keycard` for keycards, `weapon` for weapons, anything else for any
