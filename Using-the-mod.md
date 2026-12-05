<!-- languages -->
**English** · [Eesti](Using-the-mod-et) · [Русский](Using-the-mod-ru) · [Español (Latinoamérica)](Using-the-mod-es-419) · [Español (España)](Using-the-mod-es) · [Français](Using-the-mod-fr) · [Italiano](Using-the-mod-it) · [日本語](Using-the-mod-ja) · [한국어](Using-the-mod-ko) · [Polski](Using-the-mod-pl) · [Português](Using-the-mod-pt) · [Deutsch](Using-the-mod-de) · [Türkçe](Using-the-mod-tr) · [Українська](Using-the-mod-uk) · [简体中文](Using-the-mod-zh-Hans) · [繁體中文](Using-the-mod-zh-Hant)
<!-- /languages -->

## Opening the menu

On the game's main menu, the line at the bottom left shows that the mod is loaded and which version you
have, right after the game's own version: `V2.2.0 (STEAM) - V1.7.1 MOD MENU LOADED (BY RHEINWOLF)`.

Press **F1** to open and close the menu. The first time per game session, a short intro plays: one click
shows the whole text, the next click opens the menu.

**Esc** goes back: from a page to the main page, and from the main page out of the menu. Backspace and the
Start and B buttons of a controller do the same, like in the game's own menu. While the menu is open, holding
Esc can't take you out of the game by accident.

While the menu is open, the game receives no input. Click an option to turn it on or off.

**F2** uses the custom item [*shell to the back*](Cheats-and-mods#custom-item-shell-to-the-back) on your turn, when it is on. Otherwise F2 stays the game's.

![Mod menu](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/menu.png)

## Options

| Option | Default | What it does | Leaderboard and achievements |
|---|---|---|---|
| **Memory aid** | **on** | Shows how many live and blank shells are left, plus a row with one shell per round. Shells you saw with the burner phone or magnifier are colored. | stay open |
| **Large display** | off | Doubles the size of the shell display. | no effect |
| **Debug log** | off | Writes what the mod does, FPS, stutters and errors into `mods\buckshot_modmenu.log` in the game folder, line by line as it happens (at most 128 MB). See [Troubleshooting](Troubleshooting#the-debug-log). | no effect |
| **Cheats** | off | Opens the cheats page with four tabs: the shell order, invulnerable, refill your lives, the dealer down to 1 life, choose the item you draw, your items per load, flip the chambered shell, double damage and endless handcuffs. See [Cheats and mods](Cheats-and-mods). | blocked |
| **Mods** | original | Opens the mods page with three tabs: *dealer knows all* (a hardcore game), lives, shells and items per load, the item pool, and the custom item *shell to the back*. See [Cheats and mods](Cheats-and-mods#mods). | blocked |
| **Graphics** | original | Opens the graphics page with three tabs: 3D resolution up to 8K, supersampling, a beta render limit up to 16x, MSAA, FXAA, TAA, texture filters, shadow quality, bloom, the retro filter, brightness, sharpening, debanding, VSync, an FPS limit, and where the FPS display and the shell display sit. See [Graphics](Graphics). | no effect |

Your settings are saved and stay the same the next time you start the game.

**Cheats**, **Mods** and **Graphics** each open a page with tabs. Click a tab to switch to it; a star (\*)
next to a tab name means a setting on it was changed. A click switches a setting to the next value and a
right-click to the previous one. **[ RESET ]** sets the whole page back to the original, **[ BACK ]**
returns to the main page. All details are on the [Cheats and mods](Cheats-and-mods) and
[Graphics](Graphics) pages.

## The shell display

During a single-player match, the shell display shows the mod's information. It sits in the top left;
you can move it to another corner or to the top or bottom center with **Shell display** on the SCREEN
tab of the [Graphics](Graphics#screen) page.

![Shell display](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/hud.png)

- **`2 LIVE 3 BLANK`**: the shells that are left (memory aid). The numbers stay on screen for the whole
  match, between two loads they show `0 LIVE 0 BLANK`.
- **The shell row**: one shell per round, the first one is in the chamber (yellow mark).
  - **Gray outline**: a shell you haven't seen.
  - **Red / blue**: live / blank. Without *shell order*, only the shells **you** saw with the burner phone or
    the magnifier are colored. They move along when shells are fired or ejected, and an inverter flips
    them. Shells the dealer looks at stay gray. After the next load, everything is gray again.
  - With the cheat **shell order**, every shell is colored: the exact order.
- When the game's colorblind option is on, the shells use its colorblind colors (white = live, dark gray
  = blank).
- **`HARDCORE`**: the mod *dealer knows all* is on: the dealer knows every shell.
- **`DUEL`**: *dealer knows all* and *shell order* are both on: a duel on equal terms.
- **`CHEATS`** / **`MODS`**: other cheats or mods are on.
- **`F2 = SHELL TO THE BACK (2 LEFT)`**: the custom item [*shell to the back*](Cheats-and-mods#custom-item-shell-to-the-back) is on, with this many uses left in the current load.
- **`CHAMBER: INVERTED, UNKNOWN`**: an inverter flipped the shell in the chamber. The memory aid doesn't
  reveal what it turned into and keeps the numbers from before.
- **`CHEATS OFF: NO LEADERBOARD PROTECTION`**: cheats or mods are on, but the mod can't block the
  upload or the achievements safely right now, so they stay inactive (see below).
- **`LEADERBOARD: YES / NO`**: whether this run could still be uploaded to the leaderboard. This line is
  always shown during a match.

## Leaderboard and achievements

- The game only uploads scores in **Double or Nothing**, at the end of a run.
- The **memory aid** only shows what you could keep track of yourself (the numbers the game announces,
  minus the shells you saw fired or ejected, plus the shells the burner phone or magnifier showed you).
  The leaderboard stays open with it.
- As soon as **a cheat or a mod** was on during a run, even briefly, or a cheat button was used, that run
  is marked: the mod blocks its upload and keeps the game's **Steam achievements** from unlocking until
  the run is over. Turning it off again doesn't remove the mark. The next run starts clean.
- *Dealer knows all* makes the game harder, but it changes the rules, so it counts as a mod like the others.
- To turn on the first cheat or mod in the middle of a clean run, you have to **click a second time
  within 4 seconds**, so you don't lose a run by accident.
- If the mod can't block the upload or the achievements safely (for example after a game update), cheats
  and mods stay inactive in that run. The menu then shows
  `THIS RUN: CHEATS INACTIVE (NO LEADERBOARD PROTECTION)`.
- In **multiplayer** the menu and all gameplay features are off. Only the graphics settings you chose stay
  active, because they just change how the game is drawn on your own screen.
- The graphics settings never affect the leaderboard or the achievements.

The bottom of the menu always tells you where you stand, for example `THIS RUN: LEADERBOARD POSSIBLE` or
`THIS RUN: NO LEADERBOARD - A CHEAT WAS ON`. Outside a match it shows what will happen in the
**next** run.

## Language

The mod follows the game's language setting automatically. See [Translations](Translations).
