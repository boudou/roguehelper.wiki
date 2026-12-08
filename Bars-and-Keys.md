# Bars and Keys

The "Bars and keys" tab (`/rh bars`) proposes what goes on each action button and which key presses it, from the spells your character knows. Each line also shows what is on that button now and what that key does now.

You do not need this tab to use the helper. The icon and the gold border work with any layout.

## The buttons of the tab

| Button | What it does |
| --- | --- |
| Fill the bars | Creates the `RH ...` macros the list needs and puts every ticked line on its button. |
| Set the keys | Gives every ticked line its key and saves the key bindings. |
| Put the bars back | Restores the buttons that were there before the addon first changed them. |
| Put the keys back | Restores the keys that were there before the addon first changed them. |

- Nothing changes until you press one of the first two buttons, and never in combat.
- The record of what was there is saved per character, the bars also per talent set. `/rh reset` does not clear it.
- What a button held leaves the bar; no macro is deleted. A button holding something the addon could not put back (a mount, an equipment set) is left as it is.

## The game's own setting: new spells on free buttons

At the bottom of the tab (from 0.6.8) is a tick, "The game puts new spells on free buttons". It is a setting of the game itself, shown here so that you can find it.

- **Ticked** (the game's default): every spell that becomes known lands on the first free action button. A switch to your other talents makes their spells known again, so buttons you emptied fill up.
- **Unticked:** free buttons stay free. A spell learned at a trainer then has to be dragged from the spellbook.

The tick shows what the game says, and the addon changes the setting only when you click it, never in combat. It is the same setting as `/console AutoPushSpellToActionBar 0` (off) and `1` (on).

## Choosing what changes

- **Untick a line** to leave that button and its key alone. The ticks are kept for each talent set on its own.
- **Tick "Mine"** on a line to keep what that button holds now, for the active talents. It becomes the plan for the line ("yours: ..."): "Fill the bars" does not replace it, the key of the line still goes to it, and it is brought back if it leaves the button. The gold border follows it when it is a macro that casts the next ability. An empty button cannot be marked; untick the line instead.

## The proposal for Subtlety with Death Mark

| Key | Button | In combat | In stealth (the main bar swaps) |
| --- | --- | --- | --- |
| 1 | main 1 | `RH Hemorrhage` | `RH Garrote` |
| 2 | main 2 | Shank | Cheap Shot |
| 3 | main 3 | Eviscerate | Sap |
| 4 | main 4 | Death Mark | Premeditation |
| 5 | main 5 | Rupture | Pick Pocket |
| 6 | main 6 | Expose Armor | |
| Q | second 1 | Slice and Dice | same |
| E | second 2 | `RH Ghostly` | same |
| R | second 3 | `RH Kick` | same |
| F | second 4 | Gouge | same |
| Shift+Q | second 5 | Kidney Shot | same |
| Shift+E | second 6 | Garrote alone, for when `RH Ghostly` waits on its second step | same |
| Shift+F | second 7 | Blind | same |
| V | second 8 | `RH Vanish` | same |
| Shift+V | second 9 | Preparation | same |
| Z | second 10 | Feint | same |
| G | second 11 | Sprint | same |
| Shift+G | second 12 | Evasion | same |

"second" is the game's bottom left bar.

- On other builds the main bar goes on with Riposte, Blade Flurry, Adrenaline Rush and Cold Blood, and the opener in stealth follows the rotation.
- Ambush is only offered with a dagger in the main hand.
- An ability the character does not know is left out, and its button and key stay untouched.
- The Stealth key is never touched.
- R, F, V and G do something else in the game by default. The last column of the tab shows what each key would stop doing.

With two talent sets, press "Fill the bars" once on each. See [Two Talent Sets](Two-Talent-Sets).
