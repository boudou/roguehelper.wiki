# Poisons and Stones

Two small buttons, the left for the main hand, the right for the off hand. A click puts the chosen poison or sharpening stone from your bags on that weapon: the button uses the item and then the weapon. The click is yours; the addon only prepares the button.

They start in the middle of the screen, just under the icon. Untick "Lock the buttons" on the Poisons tab to drag them by the strip above them. The size is on the tab too.

## Choosing

The Poisons tab (`/rh poisons`) chooses for each hand: nothing, Instant, Deadly, Wound, Crippling, Mind-numbing or Anesthetic Poison, a sharpening stone or a weightstone. At first: Instant on the main hand, Deadly on the off hand.

Each button has **three clicks** with a choice of its own: a plain click, Shift + click and Ctrl + click. On this game a weapon can carry a poison and a stone together, so you can put the poison on the click and the stone on Ctrl, or Instant on the click and Deadly on Shift. A click with nothing chosen does nothing.

- The highest rank in your bags is taken. The tab shows what it found for each kind.
- A sharpening stone is for swords, daggers and axes, a weightstone for maces and fist weapons. The addon does not check that: the game refuses a wrong one.
- "Replace what is on the weapon without asking" is on. The button then also presses "Yes" on the question that is open at that moment, whatever it asks. Untick it to answer the game's question yourself.

## Reading a button

| Where | What it shows |
| --- | --- |
| The picture | The choice of the plain click. |
| Top | The time left on the weapon. Yellow under five minutes, a red "none" when nothing is on it. |
| Bottom left | The charges. |
| Bottom right | How many you carry. |
| A red "!" on the left | One of the three clicks is set to something the bags do not hold. |

Hold the mouse over a button to recall its settings: one line for each click with what it is set to and how many you carry (red when the bags hold none), then what is on the weapon now. A yellow line names what you carry that no click of that hand uses, for example "In the bags, on no click of this hand: Instant Poison (5)". A poison you just made changes nothing on a button until a click is set to it on the tab.

## In combat

The game does not let an addon change, move, show or hide such a button in combat. A change made in a fight is done when the fight is over; the tab says so.

## With Easy Poisons

With both addons on there are two sets of buttons. Switch Easy Poisons off in the game's addon list if you want one.

## What is not confirmed yet

The buttons appear, keep their place and their choices, and count the bags right. Not recorded in a log yet: a click that applies, the time and the charges on the button, the clicks with a key held, and what the button shows with a poison and a stone on one weapon (the game tells an addon about one thing on a weapon). If a click does nothing for you, please [report it](https://github.com/boudou/roguehelper/issues/new?template=bug_report.md).
