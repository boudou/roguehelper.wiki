# Aggro Gauge

From version 0.7.0. A small bar with a number beside the health bar of every enemy nameplate. It answers two questions: how close can I walk before that mob comes for me, and, in a group, how near am I to pulling it off the tank.

The game must show enemy nameplates (the key `V` by default). The gauge works with the game's own nameplates and with MF Nameplates; it is a frame of its own and changes nothing of either.

The idea is that of the [Aggro Gauge](https://www.curseforge.com/wow/addons/aggro-gauge) addon. This one is smaller, does less, and shares no code with it.

## Before the pull

On a hostile mob that does not fight yet:

| The bar | What it means |
| --- | --- |
| Green | You are surely farther away than the distance at which it notices you. |
| Yellow | You are close to that distance, or it cannot be told on which side of it you are. |
| Red | You are inside it. |
| Grey | The game answered nothing about the distance to this mob. |

The number is that distance in yards. It follows the game's old rule: 20 yards for a mob of your level, one yard more for each level the mob is above you and one less for each level below, never under 5 and never over 45. A mob whose level the game hides counts as ten levels above you.

There is no gauge:

- in stealth, where other rules decide who notices you;
- on a mob that does not attack by itself (a yellow name), on players, on the dead;
- alone, on a mob that fights: it is on you already.

## In a group

On a mob that fights, the bar fills with your threat and the number is the percent. At 100 the mob turns to you.

| The bar | Your threat |
| --- | --- |
| Green | Under 60 percent. |
| Yellow | 60 to 90 percent: slow down. |
| Red | 90 percent and more. |

## The Aggro tab

`/rh aggro` opens it.

| Setting | What it does |
| --- | --- |
| Show the gauge on enemy nameplates | Everything on or off. |
| Before the pull: the distance at which the mob notices you | The first half on or off. |
| In a group: your threat on a mob that fights | The second half on or off. |
| Show the number (yards, or percent of threat) | The bar alone, or the bar with its number. |
| Place: right or left of the health bar | Where the gauge sits. |
| Mobs notice me ... yards sooner or later | Adds to or takes from the distance, -10 to 10. For when you find that mobs come for you earlier or later than the number says. |

`/rh aggro on` and `/rh aggro off` switch the gauge without the window. The tab's last line and `/rh status` say on how many nameplates it is drawn and beside whose health bar.

## What it cannot know

- **The distance at which a mob notices you** is not told by the game. The rule above is the one of the first version of the game. Whether WoW Forever keeps it is not known: watch a few mobs and set the correction if it is off.
- **The distance to a mob** is not told either. The game only answers "is this spell or item in reach of that mob", for a handful of distances. So the gauge knows "between 20 and 25 yards", not "23", and yellow covers the step in which the answer lies.
- **In a fight the game may hide the threat number** from addons. The bar and its colour still follow, because the game draws them itself from the hidden number.
- Nothing of this was seen in the game yet when 0.7.0 was written. [Still to try in game](https://github.com/boudou/roguehelper/blob/main/docs/TESTING.md) has the list; an issue that says what you saw is welcome.

## If something is wrong

- **No gauge anywhere.** Are enemy nameplates on? Is the tick on the Aggro tab set? `/rh status` has a line `aggro gauge:` that says why not.
- **"off after a fault".** The gauge met something it did not expect and switched itself off; the rest of the addon goes on. The line names the fault: please put it in an [issue](https://github.com/boudou/roguehelper/issues/new?template=bug_report.md). A `/reload` starts the gauge again.
- **Every bar is grey.** The game answers none of the distance questions on your character. `/rprobe` with a mob targeted, then `/reload`, records the answers; see [Troubleshooting](Troubleshooting#record-what-the-game-does).
- **It sits on top of something** another nameplate addon draws. Try the other side of the health bar.
