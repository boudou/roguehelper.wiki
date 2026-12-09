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

The number is that distance in yards. It follows the game's old rule: 20 yards for a mob of your level, one yard more for each level the mob is above you and one less for each level below, never under 5 and never over 45. A mob whose level is a skull counts as ten levels above you. When the game hides a mob's level from the addon, the gauge takes your own level and puts a "?" behind the number.

There is no gauge:

- on a mob that does not attack by itself (a yellow name), on players, on the dead;
- alone, on a mob that fights: it is on you already.

## In stealth

From version 0.7.1 the gauge stays when you are in stealth, with another number: the distance at which a mob that **looks your way** notices you. The colours mean the same.

That distance is far shorter: about 7.5 yards for a mob of your level, one yard more for each level the mob is above you and one less for each level below, 0.6 yards less for each point in Master of Deception, never under 1 and never over 30. The gauge shows it in whole yards.

Two things to know:

- The gauge cannot tell where a mob looks. Behind a mob you can go closer than the number.
- The steps the game can tell at these distances are 5, 8, 10 and 15 yards, so the colour is coarse: yellow often means "somewhere in this step".

The numbers are the old game's rule, from memory. Whether WoW Forever keeps it is not known: the Aggro tab has a correction for stealth alone, and a tick to have no gauge in stealth.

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
| In stealth too: the distance at which a mob that looks your way notices you | Unticked, there is no gauge while you are in stealth. |
| In a group: your threat on a mob that fights | The second half on or off. |
| Show the number (yards, or percent of threat) | The bar alone, or the bar with its number. |
| Place: right or left of the health bar | Where the gauge sits. |
| Mobs notice me ... yards sooner or later | Adds to or takes from the distance, -10 to 10. For when you find that mobs come for you earlier or later than the number says. |
| In stealth they notice me ... yards sooner or later | The same for the number shown in stealth, -5 to 5. |

`/rh aggro on` and `/rh aggro off` switch the gauge without the window. The tab's last line and `/rh status` say on how many nameplates it is drawn, beside whose health bar, and why the others have none: `No gauge: 3 x it is a player, 1 x it fights and you are alone: it is on you`.

## What it cannot know

- **The distance at which a mob notices you** is not told by the game, in stealth or out of it. The rules above are those of the first version of the game. Whether WoW Forever keeps them is not known: watch a few mobs and set the correction if it is off.
- **Whether a mob can see you, or is about to,** is not told either. An addon learns only what happened: the mob fights, has you as its target, or your stealth broke.
- **The distance to a mob** is not told either. The game only answers "is this spell or item in reach of that mob", for a handful of distances. So the gauge knows "between 20 and 25 yards", not "23", and yellow covers the step in which the answer lies.
- **In a fight the game may hide the threat number** from addons. The bar and its colour still follow, because the game draws them itself from the hidden number.
- Seen in the game so far: the gauge runs and its status line tells why a nameplate has none. The distances, the colours and the threat are not seen yet. [Still to try in game](https://github.com/boudou/roguehelper/blob/main/docs/TESTING.md) has the list; an issue that says what you saw is welcome.

## If something is wrong

- **No gauge anywhere.** Are enemy nameplates on? Is the tick on the Aggro tab set? `/rh status` has a line `aggro gauge:` that says why not, with a reason for the nameplates that have none.
- **"off after a fault".** The gauge met something it did not expect and switched itself off; the rest of the addon goes on. The line names the fault: please put it in an [issue](https://github.com/boudou/roguehelper/issues/new?template=bug_report.md). A `/reload` starts the gauge again.
- **Every bar is grey.** The game answers none of the distance questions on your character. `/rprobe` with a mob targeted, then `/reload`, records the answers; see [Troubleshooting](Troubleshooting#record-what-the-game-does).
- **It sits on top of something** another nameplate addon draws. Try the other side of the health bar.
