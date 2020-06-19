The tools expect the content to follow certain rules.

# Graphics

All graphics the engine reads are PNG graphics using a specific palette. This palette is listed in python/gfxconvert.py:PALETTE_MAP.

With the sprite and font sheets, do not change the used colour scheme and placement. The main UI layout sheet is not as robust to editing as it should either.

# Config files

The main game content is described in resources/penguingamecontent.cfg and resources/penguingamescripts.script.

# Texts
The section `[text]` contains (nearly) all strings displayed as item names or in the text box.

## Locations.
The sections `[location_<LOCNAME>]` describe one location in the game. The location will be referred to as `<LOCNAME>` in scripts. Of particular note is `[location_Home]`, which is the starting location. When entering the location, the directions that are associated with a command and a script are listed in the hotspot list.

* `gfx` points to the PNG file containing the graphics for the location.
* `description` has the text describing the location upon entering it. See script command `LOCATIONTEXTEND`.
* `script_<DIR>_<CMD>` names the script invoked in conjuction to the player choosing the direction `<DIR>` and the verb 
`<CMD>`.
* `entrancescript` points to a script that is invoked when entering the location. If this is omitted, the default value of `DefaultEntryScript` will be used. (In Jäässä, it only displays the location description.)

Sample entry:
```
[location_Home]
gfx=../resources/gfx/site_home.png
description=locationHomeDesc
script_West_Go=GoSquare
entrancescript=StartGame
```

## Items

Each item is a hotspot. When the item is in player's inventory, its location is `_INVENTORY`. When the item is "nowhere", its location is `_LOST`. All items in the player's current location and in the player's inventory are listed in the list of hotspots. If the player selects an item, the list of actions associated with it are defined solely by the scripts associated with the item.

Each item is described in a section `[item_<ITEM>]` where `<ITEM>` is how the item will be referred to in scripts.

* `name` points to the name of the item in inventory; this has to be short enough to fit on one line in the inventory.
* `location` tells where the item is originally
* `script_<CMD>` says that `<CMD>` is an applicable action for the object and the value is the invoked script.
```
[item_fishfulnet]
name=name_fishfulnet
location=Store
script_Look=look_fishnet
script_Buy=buy_fishnet
```

## Special headers
`[in_files]` contains only `scripts`, which tells where the script file is located.
`[out_files]` contains the names of the includable ASM files `generate_content.py` creates.
 
***
# Scripting

The scripts in the engine are very basic and use a very limited command set.
This here is the first script executed in the game.
```
SCRIPT StartGame:
    ISSTATE 15 1
    IFTRUE DefaultEntryScript
    SET 15 1
    TEXT GameStartPrompt1
    WAITFORFIRE
    TEXT GameStartPrompt2
    WAITFORFIRE
    LOCATIONTEXTEND
```
The name of the script is `StartGame`. It starts by comparing the value of state variable 15 to 1. If that is true, the script jumps to another script, `DefaultEntryScript`. The state variable 15 is set to 1, text `GameStartPrompt1` (which is in penguingamecontent.cfg in section [text] is displayed. The game waits for the player to press fire, displays another text, waits for fire, then displays the location description and ends the script.

There are only 15 variables to compare, and the first one (0) stores the comparison results. The comparisons are all also only equality comparisons.

Commands:
* `END` ends the script. All commands that end with `END` can also end the script.
* `GOTO <LOCNAME>` moves the player to the given location.
* `SETITEMLOC <ITEMNAME> <LOCNAME>` sets the location of given item to given value (`_LOST`, `_INVENTORY` are also allowed).
* `TEXT <TEXTNAME>` displays the text `<TEXTNAME>` specified in the CFG file under `[text]'
* `IFTRUE <SCRIPTNAME>` jumps to execute another script, if the previous comparison was true. This is not a subroutine call but a jump statement, so the execution will not eventually return to the following command.
* `SET <VAR_IND> <VAR_VALUE>` sets the variable 1-15 to given value. 
* `ISLOC <LOCNAME>` compares the current location to `<LOCNAME>`. Not used in Jäässä, so not tested.
* `ISSTATE <VAR_IND> <VALUE>` compares if the value in variable 1-15 matches the given one.
* `SETTILE` is not implemented.
* `GOEND <LOCNAME>` is like `GOTO` but also ends the script.
* `TEXTEND <TEXTNAME>` is like `TEXT` but also ends the script. 
* `TAKE <ITEMNAME>` sets the location of the item to `_INVENTORY`.
* `TAKEEND <ITEMNAME>` is like `TAKE` but also ends the script.
* `ISOBJECT <ITEMNAME>` compares the target object chosen with "Use on" action to `<ITEMNAME>`. 
* `LOCATIONTEXTEND` displays the entrance text of the location and ends the execution.
* `WAITFORFIRE` displays a prompt for the player to press fire.

# Actions and directions

The actions (`<CMD>` in the above) associated with objects are currently hardcoded in `generate_content.py`. The actions are _go_, _look_, _take_, _put_, _use_, _drop_, _examine_, _talk_, _talk about_, _buy_, _eat_ and _ponder_. The "use" verb is special case in that the player names a target to use the first object on.

The directions (`<DIR>`) are _here_, _north_, _east_, _south_, _west_, _up_, _down_, _inside_, _outside_ and _back_.

# Shortcomings and "dodging" them
Scripts cannot be added or removed from objects/directions during runtime, which means if you take an object with a script for the action "take", the same action is available even when the item is in player's inventory. This can be avoided by instead placing the original item in `_LOST` and adding an almost identical item in the inventory, the difference being in the associated scripts.

"Use" action is currently hardcoded as the only one that takes a second object, which is then checked for in scripts with the `ISOBJECT` command.

All directions have one icon, all items have the same icons depending on whether they are in player's inventory or at the location. This is something to work on later.

The way the graphics are currently stored allows at most 255 different colour data for tiles. The scripts already automatically reduces the number of different colourings (say, five tiles with different patterns but lines using only colours 2 and 3 take up only one of the 255 colour codes). This is why the graphics in Jäässä do not have much dithering but horizontal striping; if the 8-pixel row of a tile is all in one colour, the other colour can be set to another value some other tile would need.