# Rogue Helper

[![Latest release](https://img.shields.io/github/v/release/boudou/roguehelper)](https://github.com/boudou/roguehelper/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/boudou/roguehelper/total)](https://github.com/boudou/roguehelper/releases)
[![CI](https://github.com/boudou/roguehelper/actions/workflows/ci.yml/badge.svg)](https://github.com/boudou/roguehelper/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/boudou/roguehelper/blob/main/LICENSE)

**[Download the latest release](https://github.com/boudou/roguehelper/releases/latest)**

Rogue Helper is an addon for rogues on **WoW Forever**. It shows the next ability to press as one icon and puts a gold border on that ability's action button. It does not press anything: the game does not let an addon cast spells, so the press stays yours.

The rotation is built from your **active talents**, so it follows a spec switch. It uses your combo points, your energy, the target's health, your cooldowns and the time left on Garrote, Rupture and Slice and Dice.

The rules follow the rogue priority list of [WoWSims Forever](https://github.com/wowsims/forever), the open simulator for this game. **Thank you to its authors**: the helper is checked against a fight of each of their rogue presets.

**It was made for Subtlety with Death Mark first.** Combat swords has been played for a few fights. Assassination, Combat daggers and plain Hemorrhage have rules too, taken from the simulator and from guides, but nobody has played them with the addon yet.

## Quick start

```mermaid
flowchart LR
    i["Install"] --> o["Type /rh"] --> m["Create the macros"] --> b["Fill the bars"] --> f["Fight"]
```

**1. Install.** Download `RogueHelper-<version>.zip` from the [latest release](https://github.com/boudou/roguehelper/releases/latest) and unpack it into `Interface\AddOns` of the game folder. Details: [Installation](Installation).

**2. Open the settings.** Log in on a rogue and type `/rh`, or click the minimap button. `/rh status` names the build it found from your talents.

**3. Create the macros.** On the Macros tab press "Create / update all". Only macros named `RH ...` are written. See [Macros](Macros).

**4. Fill the bars, if you want its layout.** The "Bars and keys" tab proposes a button and a key for each ability. Nothing changes until you press "Fill the bars" or "Set the keys", and both can be put back. See [Bars and Keys](Bars-and-Keys). You can skip this step: the helper finds your abilities wherever they are on your bars.

**5. Fight.** Press the button with the gold border, or the ability the icon shows. `/rh list` prints the priority list in use.

## What is in the addon

| Part | What it does | Page |
| --- | --- | --- |
| The icon and the gold border | Show the next ability. | [The Rotation](The-Rotation) |
| Rotation tab | Every number and every rule of the list is a setting. | [The Rotation](The-Rotation#settings) |
| Display tab | The icon's size and place, the fight clock, the look. | [Display and Looks](Display-and-Looks) |
| Macros tab | Writes the `RH ...` macros that fit your spells. | [Macros](Macros) |
| Bars and keys tab | Proposes action buttons and keys, applies them when you ask. | [Bars and Keys](Bars-and-Keys) |
| Poisons tab and four weapon buttons | A click puts a poison or a sharpening stone on a weapon: one button for each, on each hand. The mouseover names what the weapon carries. | [Poisons and Stones](Poisons-and-Stones) |
| Aggro tab and a gauge on nameplates | A small bar beside an enemy's health bar: how close you can walk before it notices you and, in a group, your threat on it. | [Aggro Gauge](Aggro-Gauge) |

## What it does not do

- It never casts, never chooses a spell for a key, and never uses an item by itself.
- It never deletes a macro and never changes a macro that is not named `RH ...`.
- It changes action buttons and key bindings only when you press a button of the "Bars and keys" tab, and never in combat.
- It cannot see buffs and debuffs. The game does not give them to addons, so the timers for Garrote, Rupture and Slice and Dice run from your own casts.

## Help

- [Troubleshooting](Troubleshooting): the icon is gone, the window is unreadable, a macro says "differs".
- [Commands](Commands): every `/rh` command.
- [Status](Status): what is tested, what was seen in the game, what is still a guess.
- [Report a bug](https://github.com/boudou/roguehelper/issues/new?template=bug_report.md) or [suggest something](https://github.com/boudou/roguehelper/issues/new?template=feature_request.md).
