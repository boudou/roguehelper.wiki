# Display and Looks

The Display tab of the settings (`/rh`).

## The icon

| Setting | What it does |
| --- | --- |
| Rogue Helper enabled | The whole helper on or off. `/rh on` and `/rh off` do the same. |
| Show the next-ability icon | Untick to keep only the gold border. |
| Lock the icon | Untick to drag the icon. `/rh lock` and `/rh unlock` do the same, and so does a right-click on the minimap button. |
| Only in combat or stealth | Hides the icon the rest of the time. |
| Fight clock under the icon | Off at first. See below. |
| Gold border on the action button of the next ability | Untick to keep only the icon. |
| Minimap button | Shows or hides it. `/rh` always opens the settings. |
| Icon size | |

"Icon back to the middle" on the tab and `/rh middle` put the icon back in the middle of the screen. `/rh middle` moves the two weapon buttons too. Use it when one is lost under another addon's frame.

## The fight clock

It shows the addon's own numbers: `~13s` before the first attack (how long it expects the fight to be), then `8 / 13s` (seconds fought / seconds expected). The expected length is what the rules about a target's last seconds use; see [The Rotation](The-Rotation#a-target-that-will-die-soon).

## Looks

"Look" chooses how the icon, its texts, the two weapon buttons and the settings window are drawn.

| Look | The icon and the weapon buttons | The settings window |
| --- | --- | --- |
| Classic (at first) | The game's own fonts, no edge. | As the game draws it: stone panel, red buttons. |
| Modern | A dark rim with a light line inside it, bigger text with an outline. | A flat dark panel, flat grey buttons, square check boxes. Gold marks the open tab, the headings and the ticks. |
| Like EllesmereUI | The modern look with the font and the outline chosen in the EllesmereUI addon, and its accent colour as the line inside the rim and on the fight clock. | The flat one in that addon's font, with its accent colour in place of the gold. |

- "Like EllesmereUI" needs the EllesmereUI addon. Without it you get the modern look, and the tab says so.
- The lines are a whole number of screen pixels wide, so they stay sharp at any UI scale.
- The gold border on the action buttons and the minimap button look the same in every look.
- The status text at the bottom of the tab (and `/rh status`) has a line `look:` with the font and the outline in use. It says so when the game refused the font.

**If a look draws the window wrong:** type `/rh look classic`. It puts the game's own look back without the window. A fault is said once in chat, and the window still opens.
