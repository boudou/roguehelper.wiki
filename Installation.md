# Installation

## Install

1. Download `RogueHelper-<version>.zip` from the [latest release](https://github.com/boudou/roguehelper/releases/latest).
2. Close the game.
3. Unpack the zip into the game's addon folder. The zip holds one folder, `RogueHelper`. Afterwards this file must exist:

   ```
   World of Warcraft\_forever_\Interface\AddOns\RogueHelper\RogueHelper.toc
   ```

4. Start the game. On the character screen open the addon list and see that "Rogue Helper" is ticked.
5. Log in on a rogue and type `/rh`. The title of the window says the version.

The icon and the two weapon buttons start in the middle of the screen. Drag them where you want them (see [Display and Looks](Display-and-Looks)).

## Update

Close the game, replace the folder `RogueHelper` with the one from the new zip, and start the game again. Your settings are kept: they are not in that folder.

A new version can bring a new file, and the game reads the list of files only when it starts. So after an update restart the game; `/reload` is not enough.

## Where your settings are

```
World of Warcraft\_forever_\WTF\Account\<account>\SavedVariables\RogueHelper.lua
```

The game writes this file only on `/reload` or when you log out. It holds your settings, the fight lengths the addon learned, the record of your old bars and keys, and what `/rprobe` wrote down.

`/rh reset` puts every setting back. It keeps the learned fight lengths and the record of your old bars.

## Remove it

1. If you used "Fill the bars" or "Set the keys" and want your old layout: press "Put the bars back" and "Put the keys back" on the "Bars and keys" tab, on each talent set.
2. Close the game and delete the folder `RogueHelper` from `Interface\AddOns`.
3. The `RH ...` macros stay, because the addon never deletes a macro. Remove them in the game's macro window (`/macro`) if you like.
4. Delete `RogueHelper.lua` from `SavedVariables` to remove the settings too.

## For developers

Let the game run the files of your clone through a junction instead of a copy (Windows, in a command prompt started as administrator):

```
mklink /J "<game folder>\_forever_\Interface\AddOns\RogueHelper" "<your clone>\RogueHelper"
```

Changed Lua is picked up on `/reload`. The offline checks and the rules of the code are in [CONTRIBUTING.md](https://github.com/boudou/roguehelper/blob/main/CONTRIBUTING.md) and [docs/DEVELOPMENT.md](https://github.com/boudou/roguehelper/blob/main/docs/DEVELOPMENT.md).
