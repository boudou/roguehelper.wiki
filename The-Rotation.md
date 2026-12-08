# The Rotation

The helper keeps a priority list. The first rule that fits is shown on the icon, and the action button that casts it gets a gold border. `/rh list` prints the list in use, `/rh status` names the build it found from your talents.

## Subtlety with Death Mark

With the default settings:

1. **Premeditation** - in stealth, at 3 or fewer combo points.
2. **Garrote** - from stealth.
3. **Garrote** - under the Ghostly Strike buff, when it is not on the target, under 5 points.
4. **Shank** - whenever ready at 80 or less energy, at 3 or fewer points.
5. **Eviscerate** - the target's last 7 seconds (under 28% health): at 3+ points.
6. **Death Mark** - whenever ready at 4+ points.
7. **Eviscerate** - instead of Rupture in the target's last 10 seconds (under 40% health): at 4+ points.
8. **Rupture** - when it is not on the target, at 4+ points.
9. **Ghostly Strike** - under 5 points, when Garrote has 4 seconds or less left.
10. **Hemorrhage** - under 5 points; saved up when Garrote is about to need Ghostly Strike.
11. A "wait" rule: hold energy when Ghostly Strike is next.
12. **Hemorrhage** - at 5 points with nothing else ready and 75 or more energy, so the energy does not run over (since 0.6.6).
13. A "wait" rule: wait for Death Mark at 5 points with nothing else ready.

With the talent Improved Slice and Dice there is one more rule, between 8 and 9: **Slice and Dice** when it is not up, from 1 point (since 0.6.6). Without the talent it is off on this build and can be ticked.

Three rules are off until you tick them, because when to spend a cooldown is your call:

- **Preparation**: when Ghostly Strike, Premeditation, Shank and the other cooldowns it resets are all spent, Rupture is on the target, and energy is at 75 or less. It sits between rules 4 and 5.
- **Vanish to Garrote again.**
- **Premeditation also in a fight** (since 0.6.6): at 3 or fewer points, between rules 5 and 6. The simulator does it; in the game it has not been tried yet.

## Where the rules come from

The list follows the rogue priority list of [WoWSims Forever](https://github.com/wowsims/forever), the open simulator for this game ([in the browser](https://www.wowsims.com/forever/rogue/dps/)). Thank you to its authors. One fight of each of the simulator's rogue presets is replayed through the helper's list; the counts and what differs on purpose are in the [README](https://github.com/boudou/roguehelper#status) and in [docs/REFERENCES.md](https://github.com/boudou/roguehelper/blob/main/docs/REFERENCES.md).

The helper differs from the simulator in two ways. It leaves the cooldowns to you (Blade Flurry, Adrenaline Rush, Vanish, Preparation: each has a tick, all off at first). And it has rules for a target's last seconds, below.

## A target that will die soon

Death Mark pays out 6 seconds after the cast and nothing if the target dies first. A bleed needs about 10 seconds to beat an Eviscerate. So near the end of a fight the list changes:

- **The last 10 seconds:** no Garrote out of stealth, no Ghostly Strike for it, no Rupture. Eviscerate takes Rupture's place. Death Mark is still cast: it has time to pay out.
- **The last 7 seconds:** no Death Mark. Eviscerate from 3 points.

On the other builds: Combat stops Slice and Dice in the last 9 seconds and spends from 3 points in the last 6; Assassination stops Slice and Dice in the last 14.

### How it knows the seconds

The game hides the target's health from addons and never says how long a target will live. The helper can only ask "is the health under X percent". So it turns seconds into percent: a target at full health is taken to last as long as targets of its kind usually do. With a 25 second fight, 7 seconds is 28% and 10 seconds is 40%. Those are the percents in the list above.

- The length is learned from your kills, separately for alone, party and raid, and for normal, elite and boss targets. Until the first kill it is a guess (alone: 25, 60 and 120 seconds). `/rh fights` shows the numbers, `/rh status` the one in use.
- In a party or raid mobs die fast, so the percents go up. When a whole fight is shorter than 10 seconds the list says "always on this kind of target" and never asks for a bleed.
- A target that lives longer than expected pushes the percents down while you fight it.
- It assumes the health falls evenly. A target your group had already hurt before your first attack counts as a short fight, so in a group the learned numbers lean short.
- The percents are fixed when you select the target. The health before the fight is hidden too, as soon as the target is alive; what the addon can read is the level, the kind (normal, elite, boss) and whether you are in a group.

## Settings

Every number in the list is a setting on the Rotation tab.

- **White lines** belong to the build shown. A tick changed on Subtlety does not show on Combat. "Defaults for this build" resets them.
- **Blue lines** are the same on every build and are stored once: Premeditation, Ghostly Strike for Garrote, Shank, Riposte, Expose Armor, Vanish, Preparation, Premeditation in a fight, Blade Flurry, Adrenaline Rush, Cold Blood, "Fight length", "No bleeds in the last" and "Rules by the time the target has left". "Shared defaults" resets them.

| Setting | What it does |
| --- | --- |
| Rules by the time the target has left | Switches every rule about a target's last seconds on or off. Off, the list is the same from the first second to the last, and the rows about seconds are gone. |
| Fight length | Sets the length of a fight yourself. 0 means learned. |
| No bleeds in the last | The 10 seconds above. 0 switches the rule off. |
| Finish in the last | The 7 seconds above. 0 switches the rule off. |
| Preparation | Off at first. |
| Premeditation ... also in a fight | Off at first. The line is there when Premeditation is ticked. |
| Slice and Dice | On a Death Mark build: on with the talent Improved Slice and Dice, off without it. On the other builds: on. |
| Vanish to Garrote again | Off at first. |
| Blade Flurry, Adrenaline Rush | Off at first: when to use them is your call (more than one target, a burst). Tick them to have them in the list. Their buttons are still in the [Bars and Keys](Bars-and-Keys) proposal. |
| Cold Blood | Before Eviscerate. On at first. |

## What the helper can read

In combat the game hides some values from addons. The helper is built around that:

| Value | In combat |
| --- | --- |
| Combo points | Readable. |
| Energy, target health | Hidden. The game itself compares them with the list's thresholds and shows the right icon; the addon never sees the numbers. |
| Cooldowns | Whether one runs is readable, the time is hidden. |
| Buffs and debuffs | Not readable at all. The timers for Garrote, Rupture, Slice and Dice and the Ghostly Strike buff start from your own casts. |

Two things follow from the last line. A timer is dropped again when the combo points show that your strike missed. And a bleed is counted for as long as your cast should last: the helper cannot see it fall off early.

## The gold border

The border sits on the action button that casts the shown ability, also when that button holds a macro (`RH Ghostly` gets the border for Garrote on its second step). In stealth the main bar swaps to its own set of buttons, and the border follows.

It is drawn on the game's own bars and on the bars of EllesmereUI, Bartender4 and Dominos. Untick "Gold border on the action button of the next ability" on the Display tab to switch it off.
