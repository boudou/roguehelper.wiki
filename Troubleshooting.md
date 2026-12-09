# Troubleshooting

Start with `/rh status`. It prints the version, the build it found from your talents, what it can read, and any fault it met.

```mermaid
flowchart TD
    a{"Does /rh open a window?"} -->|no| l["The addon does not load"]
    a -->|"yes, but unreadable"| k["/rh look classic"]
    a -->|yes| b{"What is wrong?"}
    b -->|"no icon"| i["The icon is gone"]
    b -->|"no gold border"| g["No gold border"]
    b -->|"wrong ability"| w["The icon shows the wrong ability"]
    b -->|"a macro says differs"| d["A macro says differs"]
    b -->|"a weapon button"| p["A weapon button does nothing"]
```

## The addon does not load

- The file `Interface\AddOns\RogueHelper\RogueHelper.toc` must exist. A folder inside a folder (`RogueHelper\RogueHelper\...`) is the usual mistake after unpacking.
- On the character screen, open the addon list and tick "Rogue Helper".
- The helper is for rogues. On another class there is nothing to show.

## A tab is missing, or the title shows an old version

Restart the game. The game reads the list of an addon's files only when it starts, so `/reload` does not bring a new file in.

## The icon is gone

- `/rh on`, in case the helper is switched off.
- `/rh middle` puts the icon and the weapon buttons back in the middle of the screen. Another addon's frame may be on top of them.
- On the Display tab: "Show the next-ability icon" must be ticked. With "Only in combat or stealth" ticked the icon is hidden the rest of the time.
- Without a target that you can attack the helper has nothing to suggest.

## No gold border

- "Gold border on the action button of the next ability" on the Display tab must be ticked.
- The ability must be on an action button, alone or in a macro that casts it. The border is drawn on the game's own bars and on the bars of EllesmereUI, Bartender4 and Dominos.
- In stealth the main bar swaps. The opener must be on the stealth bar.

## The icon shows the wrong ability

- `/rh list` prints the priority list in use, with the numbers. Every number is a setting on the Rotation tab. See [The Rotation](The-Rotation).
- The helper cannot see buffs and debuffs. Its timers for Garrote, Rupture and Slice and Dice start from your own casts, so it cannot see a bleed that fell off early.
- Near the end of a fight the list changes on purpose (no bleeds, Eviscerate earlier). `/rh fights` shows how long it thinks your targets live. "Rules by the time the target has left" on the Rotation tab switches that off, and `/rh fights clear` forgets what it learned.
- Premeditation, Vanish, Preparation, Blade Flurry and Adrenaline Rush each have a tick of their own on the Rotation tab.

If you think a rule is wrong, [open an issue](https://github.com/boudou/roguehelper/issues/new?template=feature_request.md) and say where the better rule comes from (a simulator file, a guide, a log).

## The settings window is unreadable

Type `/rh look classic`. It puts the game's own look back without the window. Then `/rh status` shows the fault it met; please report it.

## A macro says "differs"

The macro in the game holds another text than the list wants: you changed it, or the talents changed. "Create" writes the wanted text. If you did not change it, record the difference (below) and report it.

## A macro does nothing

- `RH Ghostly` is a cast sequence: the first press is Ghostly Strike, the second Garrote. It starts again after 8 seconds without a press, at a target change and when the fight ends.
- `RH Riposte` casts Riposte only right after you parried; at every other press it casts the builder. See [Macros](Macros).
- A macro with two `/cast` lines does not fall through to the second line while the first ability is on cooldown. That is the game, not the addon.

## After a spec switch free buttons fill up with spells

That is the game, not the addon. The game puts every spell that becomes known on the first free action button, and a spec switch makes the talents' spells known again. The addon fills buttons only when you press "Fill the bars".

To stop the game doing it, untick "The game puts new spells on free buttons" at the bottom of the "Bars and keys" tab (`/rh bars`, from 0.6.8), or type:

```
/console AutoPushSpellToActionBar 0
```

Both switch the same setting of the game. A spell learned at a trainer then no longer lands on a bar by itself: drag it from the spellbook. Tick the line again, or type `/console AutoPushSpellToActionBar 1`, to switch it back on.

From 0.6.7 the addon says a second line after a spec switch when the game placed spells, and `/rh check` and `/rh status` tell whether the setting is on.

## After a spec switch a button casts nothing

Press "Fill the bars" once on each talent set. See [Two Talent Sets](Two-Talent-Sets).

## A weapon button does nothing

- Hold the mouse over it. It lists what each click is set to and how many you carry. Red means the bags hold none; a red "!" on the button means the same.
- A click right after another one can do nothing: the first item is still being put on. Wait for it and click again.
- A grey stone button with a red bar along its top (a red "none" up to version 0.7.1) means no stone is on that weapon; the poison is on the button beside it. To have two buttons instead of four, untick "Show sharpening stones" on the Poisons tab.
- In combat the game does not let the addon change the button. A choice changed in a fight counts when the fight is over.
- A sharpening stone on a mace, or a weightstone on a sword, is refused by the game.

See [Poisons and Stones](Poisons-and-Stones).

## The bars or keys changed and I want them back

"Put the bars back" and "Put the keys back" on the "Bars and keys" tab, on the talent set that was changed. `/rh reset` does not clear the record they use.

## Red error text from the game

Please [report it](https://github.com/boudou/roguehelper/issues/new?template=bug_report.md) with the text, the version in the title of the `/rh` window, and what you were doing.

## Record what the game does

`/rprobe` writes down what the game lets an addon read. It helps with any report.

1. Out of combat type `/rprobe`. Go into stealth and type `/rprobe` again.
2. Fight one mob for 20 seconds or more. The probe takes a sample by itself 3 seconds in. It also logs every action button you press in a fight or in stealth, every cast, and every click on a weapon button.
3. Type `/reload`. Only then does the game write the results to disk.
4. The results are in `World of Warcraft\_forever_\WTF\Account\<account>\SavedVariables\RogueHelper.lua`, under `RogueProbeDB`.

That file's path holds your account name, and its lines may hold identifiers of units. Remove them before you attach it to an issue.
