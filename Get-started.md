# Welcome to the CustomNPCs wiki!

## Here I will describe you how to create and configure NPCs

Before we start, let's define some constants:

> Root directory is where npcs configs are located: {EXILED CONFIG DIRECTORY}/npcs

> Nodes directory is where nodes are stored: Root_directory/nodes

Root directory stores NPC's templates, Nodes directory stores talk nodes

All files are in .yml format

## So, Let's create our first NPC!

### 1. Create NPC template
First of all, we need to create NPC's template file
There is default_npc.yml in root directory. This file describes default npc, that summons when npc_create command is used without arguments

Here it's contents:
```yml
---
name: DEFAULT
role: 6
item_held: 24
root_node: default_node.yml
```
_name_ key is NPC's nick

_role_ is NPC's role id

_item\_held_ is id of item that npc holds 

_root\_node_ is file of the root node. **Path is relative to node's directory**

You can duplicate this file and edit these parameters as you need

### 2. Create Root Node for NPC

Nodes are essentials of NPC's dialogue system

Let's see what is default_node.yml. It's located inside the nodes directory

```yml
---
description: NOPE
reply: HELLO THERE
conditions: []
actions: []
next_nodes: []
```
_decription_ is short description of _player's_ anwer. That's what player talks to NPC. This is useless for root node.

_reply_ is NPC's reply

_conditions_ is condition's array of this node. We will talk about this later. Currently I'll only say that if at least one condition if _false_ this node will be skipped

_action_ is actions's array of this node. There are many actions, each has it's own arguments,so they are described in separate section

_next\_nodes_ is player's replies array. If it's empty NPC will end talk. Each element of this array is node's path, relative to the node's directory. For example if we have _next\_nodes: [somenode.yml,somenode1.yml]_ in _default\_node_ player will have something like that in his console:

```
[NpcName] HELLO THERE
Answers:
[0] SomeNodeDescription
[1] SomeNode1Description
```
So, it's all. You can also duplicate this file and edit it if you want.

### 3. Using NPC

To summon your NPC you can write _npc\_load <your file>_ in the Remote Admin and got your NPC in game!

To talk with NPC type _.talk_ in your console when NPC is near
To answer you'll need to type _.answ <answer number>_

You can read more about in-game usage [here]([In-Game Usage](https://github.com/gamehunt/CustomNPCs/wiki/In-Game-Usage))
