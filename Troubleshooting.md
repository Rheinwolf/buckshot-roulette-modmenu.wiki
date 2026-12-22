<!-- languages -->
**English** · [Eesti](Troubleshooting-et) · [Русский](Troubleshooting-ru) · [Español (Latinoamérica)](Troubleshooting-es-419) · [Español (España)](Troubleshooting-es) · [Français](Troubleshooting-fr) · [Italiano](Troubleshooting-it) · [日本語](Troubleshooting-ja) · [한국어](Troubleshooting-ko) · [Polski](Troubleshooting-pl) · [Português](Troubleshooting-pt) · [Deutsch](Troubleshooting-de) · [Türkçe](Troubleshooting-tr) · [Українська](Troubleshooting-uk) · [简体中文](Troubleshooting-zh-Hans) · [繁體中文](Troubleshooting-zh-Hant)
<!-- /languages -->

## Is the mod loaded?

Look at the bottom left of the game's main menu. When the mod is loaded, the game's version there is
followed by the mod's line, for example `V2.2.0 (STEAM) - V1.8.0 MOD MENU LOADED (BY RHEINWOLF)` (since
v1.5.0). It also tells you which mod version you have. If the line is missing, the game did not load the
mod: see [F1 does nothing](#f1-does-nothing).

## Checking the game log

Many problems can be narrowed down with the game log:

1. **Close the game.** The log is only written completely when the game exits.
2. Open `%APPDATA%\Godot\app_userdata\Buckshot Roulette\logs\godot.log` (paste the path into the
   Explorer address bar).
3. Search for `[ModMenu]`.

If you see a line like `[ModMenu] v1.8.0 loaded - F1 = mod menu (language: EN)`, the mod is running.
If there is no `[ModMenu]` line at all, the game didn't load the mod. When you changed graphics settings,
a second line like `[ModMenu] graphics: res=native ss=off limit=2x upscale=bilinear msaa=2 ...` lists them.
While the beta render limit is on, `[ModMenu] graphics: beta render on` appears too.

> [!WARNING]
> The log can contain your **Steam name and Steam ID**. If you post it anywhere, only copy the
> `[ModMenu]` lines and error lines, and remove anything personal.

## The debug log

For problems that are hard to catch (crashes, freezes, stutters, something that only happens now and
then), turn on **Debug log** in the mod menu. From then on the mod writes into
`mods\buckshot_modmenu.log` in the game folder, also in later sessions, until you turn it off again.
Every line has a time stamp and is saved right away, so nothing is lost when the game crashes or freezes.

It contains:

- `=== start` and `=== end` lines around every session. A start without an end means the game crashed,
  froze or was closed by force. The next session then says so in its first lines.
- Your system: Windows version, CPU, graphics card, the driver version (only read when the game starts,
  because Windows takes a few seconds for it), the largest texture your card allows, screen
  and window size, and all mod and graphics settings.
- Everything the mod does (`[mod]`), the menu and window (`[ui]`), and what everyone at the table sees
  anyway (`[game]`: each new load with its numbers, each shell fired or ejected). The hidden order only
  appears while *shell order* or *dealer knows all* is on, when the run no longer counts anyway.
- FPS, 3D resolution, video memory and stutters every 10 seconds (`[perf]`), and every moment the game
  stood still for a second or more.
- The error lines of the game's own log from your last game session (`[engine]`), with repeats counted.
  Other runs of the game exe in between (for example mod tests or tools) are skipped, so their errors
  never show up as yours.

The log keeps up to 128 MB: at 64 MB, `buckshot_modmenu.log` becomes `buckshot_modmenu.old.log`
(replacing the older one) and a new file starts. Steam IDs and your Windows user name are masked, so you
can post parts of it in an issue. The name becomes `<user>` wherever it is a folder name in a path, also
outside `C:\Users` (for example `D:\<user>\SteamLibrary`). If the game folder is not writable, the log goes next to the settings
(`%APPDATA%\Godot\app_userdata\Buckshot Roulette`) and the mod tells you so.

## F1 does nothing

- If the main menu shows no `MOD MENU LOADED` next to the game's version, the mod was not loaded at all.
  The points below help.
- **Restart the game** if it was running while you installed the mod.
- Check that the game folder contains `override.cfg` and `mods\buckshot_modmenu.gd`. If not, run the
  setup (it then offers **Repair**) or `install.bat` again and read its messages.
- **Moved the game** to another drive or Steam library? `override.cfg` holds the full path of the mod file
  and still names the old folder. Run the setup again (since v1.8.0 it notices this and offers **Repair**)
  or `install.bat`.
- If `override.cfg` exists but doesn't mention `BuckshotModMenu`, another mod or tool replaced it. Run
  the setup or `install.bat` again, or add the line by hand ([Manual installation](Installation#manual-installation)).
- Check the [game log](#checking-the-game-log) for `[ModMenu]` lines.
- In multiplayer the menu is off on purpose. F1 then only shows `MOD MENU IS OFF IN MULTIPLAYER`.

## Windows says "Windows protected your PC"

The setup is not code-signed, so SmartScreen stops it the first time. Click **More info**, then
**Run anyway**. To check that the file is the real one, compare its SHA256 checksum with the release
notes, see [Installation](Installation#windows-protected-your-pc). Or use the zip with `install.bat`
instead.

## The setup says "Buckshot Roulette was not found automatically"

Click **Change...** and choose `Buckshot Roulette.exe` in the game folder. In Steam: right-click the game,
then **Manage** → **Browse local files**. With `install.bat`, pass the folder by hand, see
[Installation](Installation#installbat-cant-find-the-game).

## "No write access to the game folder"

Steam under `C:\Program Files (x86)` needs administrator rights. In the setup, click
**Run as administrator**. With the zip, right-click `install.bat` and choose **Run as administrator**.

## The installer says "... is a link"

The game folder, its `mods` folder, `override.cfg` or another file the installer would touch is a symbolic
link, junction or hard link (for example made by a tool that moves games to another drive). For safety,
the setup and `install.bat` never write through links, because a link could point anywhere on your PC.
Replace the link with the real folder or file (or point the setup at the real game folder) and try again.

A link in a folder *above* the game folder is fine: the installers then write the game folder's real
path into `override.cfg`.

## The setup says "Version ... is installed, newer than this setup"

You started an older setup. Download the newest one from the
[latest release](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest). If you really
want the older version, click **Install ... anyway**; your settings stay.

## The setup is in the wrong language

The setup opens in the language set in the game, or in your Windows language if you haven't started the
game yet. Click the button with the globe at the top right of the window to pick another one. The setup
doesn't remember the choice and changes nothing in the game.

## The shell display doesn't show up

The display only appears during a **single-player match**. The leaderboard line is always there. The
shell numbers and the shell row only show up when the memory aid or *shell order* is on; then they stay for
the whole match (`0 LIVE 0 BLANK` between two loads). Open the menu with F1 and check the options.

It sits in the top left unless you moved it: check **Shell display** on the SCREEN tab of the
[Graphics](Graphics#screen) page.

## A shell I saw with the burner phone or magnifier stays gray

The mod recognizes the phone by the text the game shows and the magnifier by the player's animation. A
game update can change both. Check the [game log](#checking-the-game-log): the line
`[ModMenu] single-player detected (... phone/magnifier tracking: true)` means the mod found both, and
every reveal adds a line like `[ModMenu] burner phone showed shell 4` or
`[ModMenu] magnifier showed shell 1`. If it says `false` or the reveal lines are missing,
please [report it](https://github.com/Rheinwolf/buckshot-roulette-modmenu/issues/new/choose) with your
game version and language.

## The leaderboard line says NO, but I turned the cheats off

That's intended. Once a cheat or a mod was on during a run, that run stays marked, even if you turn it off
again: no leaderboard, no achievements. Your next run starts clean.

## I don't get the magnifying glass or the burner phone anymore

That's intended while the cheat *shell order* is on: you know every shell anyway. See
[Magnifying glass and burner phone](Cheats-and-mods#magnifying-glass-and-burner-phone).

## A [ USE ] button says "ONLY ON YOUR TURN" or "NOT POSSIBLE NOW"

**Refill lives**, **dealer to 1 life** and **flip chambered shell** only work in a single-player match, on
your turn, when there is something to do (for example not with full lives, or when the dealer has only 1
life left).

## "CHEATS INACTIVE (NO LEADERBOARD PROTECTION)"

In the shell display this shows as `CHEATS OFF: NO LEADERBOARD PROTECTION`. The mod couldn't find a safe
way to block the score upload or the Steam achievements, for example because a game update changed
something. To protect both, cheats and mods stay inactive in that run. The memory aid still works. Please [report it](https://github.com/Rheinwolf/buckshot-roulette-modmenu/issues/new/choose)
with your game version.

## The game looks different

Something on the [Graphics](Graphics) page is changed. Open the menu with F1: the **Graphics** row then
says `CUSTOM` instead of `ORIGINAL`. Open it: a star (\*) next to a tab name shows which tabs have changed
settings. Click **[ RESET ]** to go back to the game's original look on all tabs.

Too dark or too bright? Check **Brightness** on the SCREEN tab; 100 % is the original.

If you used **Sharp graphics** in v0.9.9 to v1.0.5, the mod carried that over as 3D resolution **Native**.

## The game runs slowly or stutters

Higher graphics settings cost performance, and the game itself is already demanding in some rooms.

1. Turn on the **FPS display** on the graphics page to see the frame rate.
2. If the **render limit** is above 2x, set it back to 2x first. The beta is extremely demanding.
3. Then lower the **3D resolution** (for example 720p or 1080p with FSR 1.0), then **MSAA**.
4. On the DETAILS tab, set **shadow resolution** back to 4096 and **shadow filter** to low.
5. FXAA and sharpening barely cost anything and still make edges look cleaner.
6. Check that the **FPS limit** on the SCREEN tab is off or above the frame rate you want.
7. **[ RESET ]** gives you the game's original performance back.

## The picture tears, or the frame rate stays at 60

Both come from the **VSync** and **FPS limit** settings on the SCREEN tab of the [Graphics](Graphics#screen)
page.

- **Tearing** (a horizontal cut through the picture when the camera moves): set VSync to **On**, or to
  **Fast** if your graphics driver supports it.
- **Frame rate stuck at your monitor's rate** (for example 60): that is VSync **On**, like in the original.
  Set it to **Off** or **Fast** for more FPS. If the frame rate stays at a lower value, check the **FPS limit**.
- **Fast** behaves like **On** when the graphics driver does not support it.

## The game froze after I changed a graphics setting

Most likely the graphics memory ran out, usually with the [beta render limit](Graphics#beta-render-limit)
(4x, 8x or 16x) together with MSAA or TAA. The game cannot catch that and stops responding.

1. Press **Ctrl+Alt+Del**, open the **Task Manager** and end Buckshot Roulette there.
2. Start the game again. If the beta was on, the mod goes back to render limit 2x by itself and shows
   `RENDER LIMIT BACK TO 2X: THE LAST GAME DID NOT END CLEANLY`. All other settings stay.
3. Before you try the beta again, turn **MSAA and TAA off**, and try a lower 3D resolution or 4x first.

## "RENDER LIMIT BACK TO 2X: THE LAST GAME DID NOT END CLEANLY"

The game was closed or crashed while the beta render limit was on, so the mod set it back to 2x to be
safe. Everything else stays as you set it. You can turn the beta on again on the [Graphics](Graphics)
page. If it keeps happening, see [the section above](#the-game-froze-after-i-changed-a-graphics-setting).

## The mod shows the wrong language

The mod uses the language set in the game's own settings. Change it there and the mod follows right away.
If a text in your language reads wrong, see [Translations](Translations).

## The mod stopped working after a game update

Remove the mod to play without it (setup → **Remove mod**, or `uninstall.bat`), and please
[open an issue](https://github.com/Rheinwolf/buckshot-roulette-modmenu/issues/new/choose) with the new
game version.

---

Still stuck? [Ask in Q&A](https://github.com/Rheinwolf/buckshot-roulette-modmenu/discussions/categories/q-a)
and include your mod version, game version and the `[ModMenu]` lines from the log.
