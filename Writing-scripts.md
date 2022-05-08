Jäästä/Step use a very simple scripting language to "make things happen". This is mostly like ASM in how conditions and jumping is handled.

Sample script from Step:

```
SCRIPT CheckAnalysisDone:
    ISSTATELEQ 7 1
    IFTRUE PassCh2
    ISSTATELEQ 8 1
    IFTRUE PassCh2
    ISSTATELEQ 9 1
    IFTRUE PassCh2
    SET 7 0
    SET 8 0
    SET 9 0
    SET 10 1
    # Build the base.
    SET 1 2
    LONGTEXT SampleAnalysisFinished
    WAITFORFIRE
    END
```

`SCRIPT X:` starts a script called X. All scripts must end a command that can end a script.

`ISSTATELEQ 7 1` reads the internal variable 7 and compares it to 1. The truth value is set to internal variable 0.

`IFTRUE PassCh2` checks the internal variable 0, and if it is true, the execution will jump to the start of the script "PassCh2". 

`SET 7 0` will set variable 7 to 0.

Line starting with # is a comment.

`LONGTEXT X` will read a text value "SampleAnalysisFinished" from the main INI file and split the text automatically on multiple pages, if necessary. Please note you cannot use the same string with TEXT or TEXTEND and also LONGTEXT.

`WAITFORFIRE` will display the "more" prompt at the text window. The script will not continue execution until the player has pressed the fire button (or spacebar).

## All script commands:

* `END` will end the script.
* `GOEND location` will move the player to location and end the script.
* `GOTO location` will move the player to location.
* `IFTRUE script` checks the previous comparison result and if true, jumps to execute script.
* `JUMP script` jumps to execute another script. Note that there are no subroutines from which to return.
* `ISITEMLOC item location` checks if the item is currently in the specified location. Updates variable 0.
* `ISLOC location` checks if the player is currently at the specified location. Updates variable 0.
* `ISOBJECT item|direction` checks if the item/location chosen as the second object in "Use" command is the given item or direction. Updates variable 0.
* `ISSTATE statenumber value` checks if the given variable (1-15) equals the given value (0-255). Updates variable 0.
* `ISSTATELEQ statenumber value` is like ISSTATE, but the comparison ma de is "less or equal". Updates variable 0.
* `LOCATIONTEXTEND` displays the location description for the current location. 
* `PLAYSOUND`
* `SET`
* `SETITEMLOC`
* `SETTILE`
* `TAKE`
* `TAKEEND`
* `TEXT`
* `TEXTEND`
* `TO_MAIN_MENU`
* `WAITFORFIRE`
