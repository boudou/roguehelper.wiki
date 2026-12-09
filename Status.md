# Status

What is checked, what was seen in the game, and what is still a guess. The newest version is 0.7.2, which is also the [latest release](https://github.com/boudou/roguehelper/releases/latest); the [changelog](https://github.com/boudou/roguehelper/blob/main/CHANGELOG.md) has every version.

## Checked offline

Every file parses and 101 tests pass against a model of the game. They cover the rotation for six builds, hidden ("secret") values, the timers, the fight lengths, the borders, the macros, the settings window and its looks, filling and restoring bars and keys, and the weapon buttons.

A test proves that the code does what the model of the game expects. It does not prove that the model is the game.

## Seen in game

December 2026, Subtlety with Death Mark, alone and in a party; a few fights on Combat swords.

- The addon loads, and the game's answers match the design. Energy and target health are hidden from addons in combat, combo points are not, and buffs and debuffs cannot be read at all, so the bleed timers run from your casts.
- In stealth the main bar swaps to its own set of buttons, and the gold border follows.
- The `RH Ghostly` cast sequence: the first press casts Ghostly Strike, the next Garrote.
- "Fill the bars" and "Set the keys" on both talent sets; each talent set has its own bars.
- `RH Riposte` works: Riposte after a parry, the builder when there is no Riposte to cast.
- The game adds a line end after the last line of every macro; the Macros tab does not count that as a difference.
- The weapon buttons keep their place and their choices and count the bags. A click and a Shift + click put the poison or the stone on the weapon. A poison and a stone sit on one weapon together. The four buttons are drawn in a row and, with the tick, in two rows.
- The settings window takes the Modern and EllesmereUI looks.
- The game's own setting that puts new spells on free buttons, switched off, stops the bars from filling after a talent switch.

## Checked against the simulator

One fight of three minutes for each preset of the [WoWSims Forever](https://www.wowsims.com/forever/rogue/dps/) rogue page is in the repository's `logs/` folder. `npm run sims` in `tools/` gives every press of a log to the helper's list and counts where the first rule that fits is the same ability. The second column has every optional cooldown ticked (Blade Flurry, Adrenaline Rush, Vanish, Preparation, Premeditation in a fight).

| Simulator preset | Helper's build | Defaults | Cooldowns ticked |
| --- | --- | --- | --- |
| Subtlety Death Mark (with Slice and Dice) | Subtlety - Death Mark | 107 of 114 | 110 of 114 |
| Death Mark no Slice | Subtlety - Death Mark | 100 of 109 | 103 of 109 |
| Hemo Seal Fate | Hemorrhage - Seal Fate | 112 of 119 | 113 of 119 |
| Combat SS | Combat - Sinister Strike | 112 of 115 | 113 of 115 |
| Combat Venom | Combat - Sinister Strike | 106 of 108 | 107 of 108 |
| Combat BS | Combat - Daggers | 89 of 93 | 90 of 93 |
| Asn Muti | Assassination - Mutilate | 99 of 104 | 99 of 104 |

What is left is known and listed in [docs/REFERENCES.md](https://github.com/boudou/roguehelper/blob/main/docs/REFERENCES.md), section 3: the cooldowns the helper leaves to you, the rules for a target's last seconds (the simulator has none for bleeds), and presses the simulator had queued before something changed.

## Not seen in game yet

The full list is [docs/TESTING.md](https://github.com/boudou/roguehelper/blob/main/docs/TESTING.md). In short:

- the [aggro gauge](Aggro-Gauge) on nameplates (0.7.0): it runs and says why a nameplate has none, the rest is not seen: the distances, the colours, the threat in a group, and the shorter distance in stealth (0.7.1);
- what each of the four weapon buttons tells with a poison and a stone on one weapon (0.6.9), the grey picture with the red bar for a weapon with nothing on it (0.7.2), Ctrl + click on a button;
- the tick for the game's setting on the "Bars and keys" tab;
- the rename of an old macro, and the two "Put ... back" buttons;
- whether the icon changes at the right moment near the end of a fight.

If you try one of these, an [issue](https://github.com/boudou/roguehelper/issues/new?template=bug_report.md) that says what you saw is welcome, also when it simply worked.

## Not played at all

The Assassination, Combat dagger and plain Hemorrhage builds. Their rules come from the simulator and from guides.
