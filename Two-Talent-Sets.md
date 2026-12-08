# Two Talent Sets

The helper follows a spec switch by itself: the list is built from the active talents.

The game keeps **macros for the character**, not for a talent set: both of your specs see the same macros. **Action bars** are different: each talent set has its own. Key bindings are shared. The addon is built around that.

## Macros

- A macro whose text depends on the talents has its own name for each case: `RH Hemorrhage` for Subtlety, `RH Sinister` for Combat. An opener with the Premeditation line ends in `+` (`RH Garrote+`). So one spec never rewrites the other's macro.
- The Macros tab lists what the active talents use. A line under the list names the other `RH ...` macros in the game. They are left as they are.
- An old macro is renamed, not made again. When an `RH ...` macro that the active talents do not use holds exactly the text of a missing one (`RH Builder` with the Hemorrhage text, say), "Create", "Create / update all" and "Fill the bars" give it the new name. A macro with another text, or one not named `RH ...`, is never renamed.

## After a switch

The addon says one line in chat, for example:

```
Combat - Sinister Strike: 1 macro missing, 2 buttons differ - /rh bars
```

It only tells; it changes nothing. In a fight the line waits for the end of the fight. The same line is in the tooltip of the minimap button (green when all is as proposed), and `/rh check` prints it.

Press "Fill the bars" once on each spec. It creates the macros that are missing and puts them on that spec's bars. Nothing of the other spec changes.

## Settings

| What | Kept for |
| --- | --- |
| White lines of the Rotation tab (opener, builder, finisher points, the seconds for finishing) | Each build on its own. |
| Blue lines of the Rotation tab | Every build, stored once. |
| The icon, the minimap button, the look, the macro options | Both specs. |
| The ticks and the "Mine" marks of the Bars and keys tab | Each talent set, as the bars are. |
| The record of your old bars | Each character and talent set. |
| The record of your old keys | Each character. |

"Build" is what the helper names from your talents, for example Subtlety with Death Mark. Two talent sets with the same build share its white lines.
