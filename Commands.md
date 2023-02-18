Commands are the heart of all scripts, they are used as instructions for scripts to tell what to do next.

Kittykeys version 1.7.2 supports following commands:


## CONSUME

_Clicks on the first match of an inventory item by name or ID._
## Syntax: 
`CONSUME Item_Name_1|Item_ID_1[,Item_Name_2|Item_ID_2,...] [Identifier]`

- To specify multiple items, separate each with a comma and no space. 
- When specifying items by name, use underscores instead of spaces, and do not use quotes; in this mode, you can also use asterisks as wildcards
- Optionally, the numeric Identifier can be used with a single item if the desired action is not the default action for that item (i.e., if it is not the left-click action). 

### Examples: 
```json
// Consume anything with "cake" somewhere in the name
CONSUME *cake*
// Guzzle the Dwarven rock cake. "Guzzle" has an Identifier of 4
CONSUME Dwarven_Rock_cake 4 
// This is equivalent, it also guzzles the rock cake
CONSUME *Rock_cake 4
```

### Notes: 
- Generally, you should prefer IDs, as they are more precise. However, in certain situations, a wildcard is required. 
  When consuming potions or multiple food items, use the names:

```json
// GOOD: Consume the first available Sara brew (any dose)
CONSUME Saradomin_brew*
// GOOD: Triple eat in a single tick
CONSUME Shark,Saradomin_brew*,*karambwan*
// BAD: Using the ID for Saradomin Brew(4) would ignore any 3-, 2-, or 1-dose brews. 
CONSUME 6685
```

### Demo:  
!(Demo GIF for CONSUME)[https://imgur.com/1XR1b7s]


## CONSUME_ALL

_Clicks on all inventory items by name or ID._

### Syntax:
`CONSUME_ALL Item_Name_1|Item_ID_1[,Item_Name_2|Item_ID_2,...] [Identifier]`
- To specify multiple items, separate each with a comma and no space. 
- When specifying items by name, use underscores instead of spaces, and do not use quotes; in this mode, you can also use asterisks as wildcards
- Optionally, the numeric Identifier can be used with a single item if the desired action is not the default action for that item (i.e., if it is not the left-click action). 

Example: `CONSUME_ALL *logs* 7`

Demo:  
https://imgur.com/ISznuS5

## EMOTE
EMOTE EmoteName - performs emote by name. Example: `EMOTE DANCE`

Demo:  
https://imgur.com/3E6hRi4

## ITEM_USE
ITEM_USE ItemName1/ItemID1 ItemName2/ItemID2 - Combines inventory item 1 on item 2. Example: `ITEM_USE feather *dart_tip*`

Demo:  
https://imgur.com/7stedcZ

## ITEM_NPC
ITEM_NPC ItemName/ItemID - Uses item on your NPC target. Example `ITEM_NPC 1778`

Demo:  
https://imgur.com/hbRJSum

## ITEM_OBJECT
ITEM_OBJECT ItemName1/ItemID1 GameObjectID - Uses item on first found game object. Example `ITEM_OBJECT 1778 26711`

Demo:  
https://imgur.com/a/2mUb4vO

## MOVE
MOVE X Y - Moves relatively to your own player's current location. Example `MOVE -1 -1`

Demo:  
https://imgur.com/tl9EtDV

## QUICK_PRAYER
QUICK_PRAYER [0/1] - Toggles (always clicks), activates or deactivates quick prayers. Exaple: `QUICK_PRAYER 0` always turns off, `QUICK_PRAYER 1` always turns on, `QUICK_PRAYER` toggles.

Demo:  
https://imgur.com/oOFjtej

## PRAYER
PRAYER_NAME [0/1] - Toggles (always clicks), activates or deactivates prayer. Example `PIETY 0` always turns off´, `EAGLE_EYE 1` always turns on and `PROTECT_FROM_MELEE` toggles.

Demo:  
https://imgur.com/tBxI1AB

## SLEEP
SLEEP [minMS/exactMS] [maxMS] - Sleeps for exact or random delay. Example: `SLEEP 600 900`

## SPECIAL
SPECIAL - Activates special attack. Example `SPECIAL`

## SPELL
SPELL_NAME [1/ItemName/ItemID/GameObjectName/GameObjectID] - Casts spell on your current target, item or object by name or enables left click casting.
Example: `ICE_BARRAGE 1` enables left click casting until another script runs or you change weapon. `HIGH_LEVEL_ALCHEMY *arrows*` alchs arrows found. `FIRE_SURGE` casts blood barrage to your target automatically.

Demo:  
https://imgur.com/z3VPXS2<br>https://imgur.com/d7mHUfS<br>https://imgur.com/NRkpH1J

## TARGET
TARGET [MenuAction] - Clicks on your target. Optional menuaction can be used when for example thieving NPCs, leaving it out would try to attack it.

Demo:  
https://imgur.com/PEXvs0S

## TARGET_SET
TARGET_SET - Used with NPC_SPAWN event, sets your target to the triggered NPC

## TARGET_UNSET
UNSET_TARGET - Unsets your current target

## WALK_TARGET
WALK_TARGET - Walks under your target's current location coordinates

Demo:  


## UNEQUIP
UNEQUIP ItemName1/ItemID1 - Unequips gear from equipment tab. Example `UNEQUIP *mystic*`, `UNEQUIP *ring*`

Demo:  
https://imgur.com/4Xqs5Zy

## WIELD
WIELD ItemName1/ItemID1,ItemName2/ItemID2 - Wields items from your inventory. Example `WIELD *mystic*`

Demo:  
https://imgur.com/PMg4np5

## WITHDRAW
WITHDRAW ItemName1/ItemID1 AMOUNT - Withdraws items from your bank. Example `WITHDRAW water_rune 7`

Demo:  
https://imgur.com/MJftNNl

## BANK_WIELD
BANK_WIELD ItemName1/ItemID1,ItemName2/ItemID2 - Wields items from your bank inventory. Example: `BANK_WIELD 4089,4113,4105,4097`

Demo:  
https://imgur.com/dWYJiP8

## PICKUP
PICKUP [1] - Picks item up, only supported after item spawn trigger. Use 1 to telegrab instead of picking up by walking.

Demo:  
https://imgur.com/UalPwFe

## GAME_OBJECT
GAME_OBJECT GameObjectName/GameObjectID [MenuAction] - Clicks on first game object found. Optional menuaction can be used if the wanted action is not the top (usually left click one). Example `GAME_OBJECT 12308`

Demo:  
https://imgur.com/8G9ThTe

## WALL_OBJECT
WALL_OBJECT WallObjectName/WallObjectID [MenuAction] - Clicks on first wall object found. Optional menuaction can be used if the wanted action is not the top (usually left click one). Example `WALL_OBJECT *vein*`

## NPC
NPC NpcID [MenuAction] - Clicks on first NPC found. Optional menuaction can be used when for example thieving NPCs, leaving it out would try to attack it (usually left click option).

## CUSTOM
Your action is not supported? Plugin also let's you perform ANY action. Simply goto kittykeys > settings > log clicks to chat. This allows you to see what the parameters for your click were. Typing the same numbers in CUSTOM action will repeat this. IMPORTANT! Do note that this will not work for things, where the identifier or parameters will change, such as clicking on game objects, inventory items in different slots etc. Those have their own command which you should use instead of this.

Example: "I want to toggle run, but there's no such command". Click on run and then see which numbers the plugin prints to your chat. Type these as custom command. 

Demo:  
https://imgur.com/YbIhHM9
Example:  
https://imgur.com/1XR1b7s

## CONSUME_ALL
CONSUME_ALL Item_Name_1|Item_ID_1[,Item_Name_2|Item_ID_2,...] [Identifier] 
 Clicks on all inventory items by name or ID. Use comma to separate names or IDs and use underscore instead of space. Optional identifier can be used if the wanted action is not the top (usually left click one). Example: `CONSUME_ALL *logs* 7`

Example:  
https://imgur.com/ISznuS5

## EMOTE
EMOTE EmoteName - performs emote by name. Example: `EMOTE DANCE`

Example:  
https://imgur.com/3E6hRi4

## ITEM_USE
ITEM_USE ItemName1/ItemID1 ItemName2/ItemID2 - Combines inventory item 1 on item 2. Example: `ITEM_USE feather *dart_tip*`

Example:  
https://imgur.com/7stedcZ

## ITEM_NPC
ITEM_NPC ItemName/ItemID - Uses item on your NPC target. Example `ITEM_NPC 1778`

Example:  
https://imgur.com/hbRJSum

## ITEM_OBJECT
ITEM_OBJECT ItemName1/ItemID1 GameObjectID - Uses item on first found game object. Example `ITEM_OBJECT 1778 26711`

Example:  
https://imgur.com/a/2mUb4vO

## MOVE
MOVE X Y - Moves relatively to your own player's current location. Example `MOVE -1 -1`

Example:  
https://imgur.com/tl9EtDV

## QUICK_PRAYER
QUICK_PRAYER [0/1] - Toggles (always clicks), activates or deactivates quick prayers. Exaple: `QUICK_PRAYER 0` always turns off, `QUICK_PRAYER 1` always turns on, `QUICK_PRAYER` toggles.

Example:  
https://imgur.com/oOFjtej

## PRAYER
PRAYER_NAME [0/1] - Toggles (always clicks), activates or deactivates prayer. Example `PIETY 0` always turns off´, `EAGLE_EYE 1` always turns on and `PROTECT_FROM_MELEE` toggles.

Example:  
https://imgur.com/tBxI1AB

## SLEEP
SLEEP [minMS/exactMS] [maxMS] - Sleeps for exact or random delay. Example: `SLEEP 600 900`

## SPECIAL
SPECIAL - Activates special attack. Example `SPECIAL`

## SPELL
SPELL_NAME [1/ItemName/ItemID/GameObjectName/GameObjectID] - Casts spell on your current target, item or object by name or enables left click casting.
Example: `ICE_BARRAGE 1` enables left click casting until another script runs or you change weapon. `HIGH_LEVEL_ALCHEMY *arrows*` alchs arrows found. `FIRE_SURGE` casts blood barrage to your target automatically.

Example:  
https://imgur.com/z3VPXS2  
https://imgur.com/d7mHUfS  
https://imgur.com/NRkpH1J

## TARGET
TARGET [MenuAction] - Clicks on your target. Optional menuaction can be used when for example thieving NPCs, leaving it out would try to attack it.

Example:  
https://imgur.com/PEXvs0S

## TARGET_SET
TARGET_SET - Used with NPC_SPAWN event, sets your target to the triggered NPC

## TARGET_UNSET
UNSET_TARGET - Unsets your current target

## WALK_TARGET
WALK_TARGET - Walks under your target's current location coordinates

Example:  


## UNEQUIP
UNEQUIP ItemName1/ItemID1 - Unequips gear from equipment tab. Example `UNEQUIP *mystic*`, `UNEQUIP *ring*`

Example:  
https://imgur.com/4Xqs5Zy

## WIELD
WIELD ItemName1/ItemID1,ItemName2/ItemID2 - Wields items from your inventory. Example `WIELD *mystic*`

Example:  
https://imgur.com/PMg4np5

## WITHDRAW
WITHDRAW ItemName1/ItemID1 AMOUNT - Withdraws items from your bank. Example `WITHDRAW water_rune 7`

Example:  
https://imgur.com/MJftNNl

## BANK_WIELD
BANK_WIELD ItemName1/ItemID1,ItemName2/ItemID2 - Wields items from your bank inventory. Example: `BANK_WIELD 4089,4113,4105,4097`

Example:  
https://imgur.com/dWYJiP8

## PICKUP
PICKUP [1] - Picks item up, only supported after item spawn trigger. Use 1 to telegrab instead of picking up by walking.

Example:  
https://imgur.com/UalPwFe

## GAME_OBJECT
GAME_OBJECT GameObjectName/GameObjectID [MenuAction] - Clicks on first game object found. Optional menuaction can be used if the wanted action is not the top (usually left click one). Example `GAME_OBJECT 12308`

Example:  
https://imgur.com/8G9ThTe

## WALL_OBJECT
WALL_OBJECT WallObjectName/WallObjectID [MenuAction] - Clicks on first wall object found. Optional menuaction can be used if the wanted action is not the top (usually left click one). Example `WALL_OBJECT *vein*`

## NPC
NPC NpcID [MenuAction] - Clicks on first NPC found. Optional menuaction can be used when for example thieving NPCs, leaving it out would try to attack it (usually left click option).

## CUSTOM
Your action is not supported? Plugin also let's you perform ANY action. Simply goto kittykeys > settings > log clicks to chat. This allows you to see what the parameters for your click were. Typing the same numbers in CUSTOM action will repeat this. IMPORTANT! Do note that this will not work for things, where the identifier or parameters will change, such as clicking on game objects, inventory items in different slots etc. Those have their own command which you should use instead of this.

Example: "I want to toggle run, but there's no such command". Click on run and then see which numbers the plugin prints to your chat. Type these as custom command. 

Example:  
https://imgur.com/YbIhHM9