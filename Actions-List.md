## BroadcastAction

Arguments:

`text` - broadcast's text

`global` - if true, broadcast is sent to all players

## DieAction

Arguments:

`spawn_ragdoll` - if true NPCs ragdoll will be spawned

## ConsumeHealthAction

Arguments:

`amount` - amount of health to be consumed from player

## GiveHeathAction

Arguments:

`amount` - amount of health to give 

## EnableEffectAction

Arguments:

`type` - string of effect that will be enabled 

## DisableEffectAction

Arguments:

`type` - string of effect that will be disabled 

## GiveItemAction

Arguments:

`item_type` - id of an item, that will be given to player

## RetrieveItemAction

Arguments:

`item_type` - id of an item, that will be retrieved from player

## HeldItemAction

Arguments:

`item_type` - id of an item, that NPC will hold

## BlackoutAction

Arguments:

`duration` - blackout duration

`hcz_only` - if true, blackout will be only in hard contaiment zone

## ChangeRoleAction

Arguments:

`preserve_position` - if true, position of the player will be saved, if false player will be teleported on role's spawn

`role` - new player's role

## ChangeSelfRoleAction

Arguments:

`preserve_position` - if true, position of the NPC will be saved, if false NPC will be teleported on role's spawn

`role` - new NPC's role

## NukeStartAction

Arguments:

`instant` - if true, detonation will be instant

`lock` - if true, warhead can't be deactivated

## NukeStopAction

Arguments: Nope

## StartDecontaminationAction

Arguments: Nope

## SwitchGodAction

Arguments: 

`value` - value for godmode on current NPC

## MoveAction
Makes NPC walking to the specific direction

Arguments:

`direction` - forward, backward, right, left or jump

`duration` - duration of the walk

## RotationAction
Rotates NPC by specific angles

Arguments:

`absolute` - if true angles are absolute, otherwise relative to current

`x` - x axis angle

`y` - y axis angle

## RoundEndAction

Arguments: Nope

## CassieAction

`message` - CASSIE message

`held` - make hold (?)

`noise` - male noise (?)

