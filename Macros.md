# Macros

The Macros tab (`/rh macros`) lists macros that fit your spells.

- **Create** writes one macro. **Create / update all** writes every macro of the list that is missing or differs.
- **Pick up** puts a macro on the cursor so you can drop it on a bar.
- Only macros named `RH ...` are ever written. No macro is ever deleted, and macros can only be written out of combat.

| Macro | What it does | State |
| --- | --- | --- |
| `RH Hemorrhage`, `RH Sinister`, `RH Backstab`, `RH Mutilate` | Starts auto-attack and casts the builder. One macro for each builder, named after it. | Plain |
| `RH Garrote`, `RH Cheap Shot`, `RH Ambush` | The opener; can cast Pick Pocket first. | Plain |
| `RH Garrote+`, `RH Cheap Shot+`, `RH Ambush+` | The same opener with Premeditation first (only with the talent and the option ticked). | Plain |
| `RH Ghostly Ctrl` | Ghostly Strike; hold Ctrl for Garrote. | Plain |
| `RH Ghostly` | Ghostly Strike on the first press, Garrote on the second. | Works in game |
| `RH Riposte` | Riposte when a parry allows it, otherwise the builder. | Works in game |
| `RH Cold Blood` | Cold Blood and Eviscerate in one press. | Plain |
| `RH Stealth`, `RH Vanish`, `RH Kick` | Small quality-of-life versions. | Plain |

The Macros tab marks a macro "(experimental)" while it is not confirmed in game. None is marked now: `RH Riposte` lost the mark in 0.6.10, after it was reported working.

## What a macro cannot do

A macro cannot pick an ability by combo points, energy or cooldown. That is why the helper shows the next ability and you press its button.

"Ghostly Strike when ready, otherwise Hemorrhage" on two `/cast` lines was tried in game. It does nothing while Ghostly Strike is on cooldown, so the addon does not offer it. `RH Ghostly` is a cast sequence instead: one press for Ghostly Strike, the next for Garrote. The sequence starts again after 8 seconds without a press, at a target change and when the fight ends. When it waits on its second step and you need Garrote now, the Bars and keys proposal has a plain Garrote on Shift+E.

## "differs"

The tab says "differs" when a macro in the game holds another text than the list wants. Line ends and spaces at the end do not count: the game gives a text back with a line end after the last line.

If a macro says "differs" and you did not change it, type `/rprobe` and `/reload`. The probe writes down the exact place of the first difference (see [Troubleshooting](Troubleshooting#record-what-the-game-does)).

## Macros of your other spec and of older versions

A line under the list names the other `RH ...` macros in the game: those of your other talent set, or from an older version. They are left as they are. See [Two Talent Sets](Two-Talent-Sets) for why a macro has one name per builder.

`RH Builder` and `RH Ghostly Hemo` are from older versions and no longer used. Remove them yourself in the game's macro window (`/macro`) when you like.
