# Poisons and Stones

Four small buttons in a row, two for each weapon:

| Button | For | What a click does |
| --- | --- | --- |
| 1 | Main hand | Puts the chosen poison (or whatever you chose) on the main hand weapon. It has three clicks. |
| 2 | Off hand | The same for the off hand weapon. |
| 3 | Main hand, stone | Puts the chosen sharpening stone or weightstone on the main hand weapon. |
| 4 | Off hand, stone | The same for the off hand weapon. |

A click uses the item from your bags and then the weapon. The click is yours; the addon only prepares the button.

On this game a weapon can carry a poison and a stone together. That is why each weapon has a button for each, with its own time left.

They start in the middle of the screen, just under the icon. Untick "Lock the buttons" on the Poisons tab to drag them by the strip above them. The size is on the tab too.

## Two rows instead of one

Tick **"Stones under the poisons"** on the Poisons tab (from version 0.7.1). Each stone button then sits under the poison button of its weapon: two rows of two. The poison buttons stay where they are; unticked, the stone buttons go back to their right.

## Two buttons instead of four

Untick **"Show sharpening stones"** on the Poisons tab (`/rh poisons`). The two stone buttons go away and the first two stay exactly where they are. You can still put a stone on Shift + click or Ctrl + click of the first two.

## Choosing

The Poisons tab has a line for each kind (nothing, Instant, Deadly, Wound, Crippling, Mind-numbing or Anesthetic Poison, a sharpening stone, a weightstone) and four columns for each hand:

| Column | What it sets |
| --- | --- |
| click | A plain click on the hand's first button. At first: Instant Poison on the main hand, Deadly Poison on the off hand. |
| Shift | Shift + click on the first button. At first: nothing. |
| Ctrl | Ctrl + click on the first button. At first: nothing. |
| stone | Any click on the hand's stone button: a sharpening stone, a weightstone or nothing. At first: a sharpening stone. |

A click with nothing chosen does nothing.

- The highest rank in your bags is taken. The tab shows what it found for each kind.
- A sharpening stone is for swords, daggers and axes, a weightstone for maces and fist weapons. The addon does not check that: the game refuses a wrong one.
- "Replace what is on the weapon without asking" is on. The button then also presses "Yes" on the question that is open at that moment, whatever it asks. Untick it to answer the game's question yourself.

## Reading a button

| Where | What it shows |
| --- | --- |
| The picture | The first button: the choice of the plain click. The stone button: its stone. In colour when that part is on the weapon. Grey, with a thin red bar along the top, when it is not (up to version 0.7.1 a red "none" stood there). Grey too when the bags hold none of it. |
| Top | The time left of that button's own part: the poison on the first button, the stone on the stone button. Yellow under five minutes. |
| Bottom left | The charges of the poison. |
| Bottom right | How many you carry. A red 0 when the bags hold none. |
| A red "!" on the left | One of the three clicks of that first button is set to something the bags do not hold. |

A first button whose plain click is a stone shows the stone's time.

## The mouseover

Hold the mouse over a button. It tells:

- one line for each click with what it is set to and how many you carry, red when the bags hold none;
- on the first buttons, a yellow line for what you carry that no click of that hand uses, for example "In the bags, on no click of this hand: Deadly Poison V (5)". A poison you just made changes nothing on a button until a click is set to it on the tab;
- what is on the weapon now, by the game's own names, the poison and the stone each on a line: "On the weapon now: Instant Poison V, 29m left, 150 charges" and "On the weapon now: Sharpened +6, 30m left";
- in red what is missing: "No stone on the weapon now", "No poison on the weapon now" or "On the weapon now: nothing".

The addon counts the bags again when the mouse comes over a button and when the Poisons tab opens.

The time of a poison is to the second. The time of a stone that shares the weapon with a poison comes from the weapon's tooltip, which counts in whole minutes.

## In combat

The game does not let an addon change, move, show or hide such a button in combat. A change made in a fight is done when the fight is over; the tab says so.

## With Easy Poisons

With both addons on there are two sets of buttons. Switch Easy Poisons off in the game's addon list if you want one.

## What is confirmed, and what is not

Recorded in the game: a click and a Shift + click put the item on the weapon and the count in the bags drops by one; a poison and a stone sit on one weapon together; the game's own call then tells an addon about the poison only, and the weapon's tooltip names both. The addon reads both.

Seen in the game: the four buttons in a row and in two rows. Not seen yet: what each button tells with a poison and a stone on one weapon, the grey picture with the red bar (version 0.7.2), Ctrl + click, a weightstone (its name on the weapon is a guess until then), and what the game tells in combat with something on the weapon. A click right after another one can do nothing: the first is still being put on. If a button tells something else than your weapon carries, please [report it](https://github.com/boudou/roguehelper/issues/new?template=bug_report.md).
