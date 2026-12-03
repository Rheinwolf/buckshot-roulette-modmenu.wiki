## Opening the menu

On the game's main menu, the line at the bottom left shows that the mod is loaded and which version you
have, right after the game's own version: `V2.2.0 (STEAM) - V1.5.0 MOD MENU LOADED (BY RHEINWOLF)`.

Press **F1** to open and close the menu. The first time per game session, a short intro plays: one click
shows the whole text, the next click opens the menu.

While the menu is open, the game receives no input. Click an option to turn it on or off.

![Mod menu](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/menu.png)

## Options

| Option | Default | What it does | Leaderboard |
|---|---|---|---|
| **Memory aid** | **on** | Shows how many live and blank shells are left, plus a row with one shell per round. Shells you saw with the burner phone or magnifier are colored. | stays open |
| **Cheat mode** | off | Colors every shell in the row, so you see the exact order all the time. The shell in the chamber is marked yellow. | blocked |
| **Duel mode** | off | The dealer knows every shell too. Cards on the table on both sides. | blocked |
| **Large display** | off | Doubles the size of the shell display. | no effect |
| **Debug log** | off | Writes what the mod does, FPS, stutters and errors into `mods\buckshot_modmenu.log` in the game folder, line by line as it happens (at most 128 MB). See [Troubleshooting](Troubleshooting#the-debug-log). | no effect |
| **Graphics** | original | Opens the graphics page with three tabs: 3D resolution up to 8K, supersampling, a beta render limit up to 16x, MSAA, FXAA, TAA, texture filters, shadow quality, bloom, the retro filter, brightness, sharpening, debanding, VSync, an FPS limit, and where the FPS display and the shell display sit. See [Graphics](Graphics). | no effect |

Your settings are saved and stay the same the next time you start the game.

The graphics page has three tabs: **QUALITY**, **DETAILS** and **SCREEN**. Click a tab to switch to it; a
star (\*) next to a tab name means a setting on it was changed. A click switches a setting to the next value
and a right-click to the previous one. **[ RESET ]** brings back the game's original look on all tabs,
**[ BACK ]** returns to the main page. All details are on the [Graphics](Graphics) page.

## The shell display

During a single-player match, the shell display shows the mod's information. It sits in the top left;
you can move it to another corner or to the top or bottom center with **Shell display** on the SCREEN
tab of the [Graphics](Graphics#screen) page.

![Shell display](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/hud.png)

- **`2 LIVE 3 BLANK`**: the shells that are left (memory aid). The numbers stay on screen for the whole
  match, between two loads they show `0 LIVE 0 BLANK`.
- **The shell row**: one shell per round, the first one is in the chamber (yellow mark).
  - **Gray outline**: a shell you haven't seen.
  - **Red / blue**: live / blank. Without cheat mode, only the shells **you** saw with the burner phone or
    the magnifier are colored. They move along when shells are fired or ejected, and an inverter flips
    them. Shells the dealer looks at stay gray. After the next load, everything is gray again.
  - With **cheat mode**, every shell is colored: the exact order.
- When the game's colorblind option is on, the shells use its colorblind colors (white = live, dark gray
  = blank).
- **`DUEL`**: duel mode is on.
- **`CHAMBER: INVERTED, UNKNOWN`**: an inverter flipped the shell in the chamber. The memory aid doesn't
  reveal what it turned into and keeps the numbers from before.
- **`CHEATS OFF: NO LEADERBOARD PROTECTION`**: cheat mode or duel mode is on, but the mod can't block the
  upload safely right now, so they stay inactive (see below).
- **`LEADERBOARD: YES / NO`**: whether this run could still be uploaded to the leaderboard. This line is
  always shown during a match.

## Leaderboard rules

- The game only uploads scores in **Double or Nothing**, at the end of a run.
- The **memory aid** only shows what you could keep track of yourself (the numbers the game announces,
  minus the shells you saw fired or ejected, plus the shells the burner phone or magnifier showed you).
  The leaderboard stays open with it.
- As soon as **cheat mode or duel mode** was on during a run, even briefly, that run is marked and the mod
  blocks its upload. Turning the option off again doesn't remove the mark. The next run starts clean.
- To turn cheat mode or duel mode on in the middle of a clean run, you have to **click a second time
  within 4 seconds**, so you don't lose a run by accident.
- If the mod can't block the upload safely (for example after a game update), cheat mode and duel mode
  stay inactive in Double or Nothing. The menu then shows
  `THIS RUN: CHEATS INACTIVE (NO LEADERBOARD PROTECTION)`.
- In **multiplayer** the menu and all gameplay features are off. Only the graphics settings you chose stay
  active, because they just change how the game is drawn on your own screen.
- The graphics settings never affect the leaderboard.

The bottom of the menu always tells you where you stand, for example `THIS RUN: LEADERBOARD POSSIBLE` or
`THIS RUN: NO LEADERBOARD - CHEAT MODE WAS ON`. Outside a match it shows what will happen in the
**next** run.

## Language

The mod follows the game's language setting automatically. See [Translations](Translations).
