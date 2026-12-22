<!-- languages -->
**English** · [Eesti](FAQ-et) · [Русский](FAQ-ru) · [Español (Latinoamérica)](FAQ-es-419) · [Español (España)](FAQ-es) · [Français](FAQ-fr) · [Italiano](FAQ-it) · [日本語](FAQ-ja) · [한국어](FAQ-ko) · [Polski](FAQ-pl) · [Português](FAQ-pt) · [Deutsch](FAQ-de) · [Türkçe](FAQ-tr) · [Українська](FAQ-uk) · [简体中文](FAQ-zh-Hans) · [繁體中文](FAQ-zh-Hant)
<!-- /languages -->

### Is this an official mod?

No. It's a fan mod made by a hobby modder. It is not affiliated with or endorsed by Mike Klubnika or
CRITICAL REFLEX.

### Does it change game files?

No. The setup (or `install.bat`) only adds `override.cfg` and `mods\buckshot_modmenu.gd` to the game
folder. The game reads `override.cfg` at startup and loads the mod as well. See
[Installation](Installation#what-the-installers-change).

### Is the setup exe safe? Windows warns about it.

The warning ("Windows protected your PC") comes because the exe is not code-signed: a signing
certificate costs money every year, which a free hobby mod doesn't have. Click **More info**, then
**Run anyway**. The setup only writes the two files above, downloads nothing and changes nothing else.
Its source code is [`setup/Setup.cs`](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/setup/Setup.cs),
and the release notes list the SHA256 checksum of every download, so you can check yours with
`Get-FileHash`. If you'd rather not run an exe, take the zip: `install.bat` runs `install.ps1`, a plain
PowerShell script you can read before running it.

### Is the memory aid cheating?

It only shows what you could keep track of yourself: the numbers the game announces when it loads the
shotgun, minus the shells that were fired or ejected in front of you, and the shells the burner phone or
the magnifier showed you. That's why the leaderboard stays open with it. Whether that counts as fair is ultimately up to the developer and the community. If you
want to be sure, turn it off.

### Can a run with cheats or mods get onto the leaderboard or unlock achievements?

No. As soon as a cheat or a mod was on during a run, the mod blocks the score upload for that run and
keeps the game's Steam achievements from unlocking until the run is over. If it can't block both safely,
cheats and mods stay inactive in that run. See
[Leaderboard and achievements](Using-the-mod#leaderboard-and-achievements).

### What's the difference between cheats and mods?

**Cheats** help you: the shell order, lives, items, the shotgun. **Mods** change the rules for both sides:
lives, shells and items per load, the item pool, a custom item that sends the chambered shell to the back,
and *dealer knows all*, which even makes the game much harder. Both cost the run its leaderboard entry and achievements. See [Cheats and mods](Cheats-and-mods).

### Where did cheat mode and duel mode go?

Since v1.6.0, *cheat mode* is the cheat **shell order** (cheats page, KNOWLEDGE tab) and *duel mode* is the
mod **dealer knows all** (mods page, RULES tab). Your old settings are taken over.

### Why don't I get the magnifying glass or the burner phone anymore?

With the cheat *shell order* you already know every shell, so these two items would be useless: you no
longer draw them, and your other items come more often instead. The dealer still gets them. The same goes
the other way round for the dealer with *dealer knows all*. To keep them anyway, set them to **On** in the
item pool. See [Magnifying glass and burner phone](Cheats-and-mods#magnifying-glass-and-burner-phone).

### Does it work in multiplayer?

No. In multiplayer the menu and all gameplay features are off, and F1 shows
`MOD MENU IS OFF IN MULTIPLAYER`. The mod will not get multiplayer or online cheats. Only the graphics
settings you chose in single-player stay active, because they just change how the game is drawn on your
own screen.

### Can it make the game look sharper, in 4K or 8K?

Yes. The [Graphics](Graphics) page in the menu sets the 3D resolution (720p up to 4320p (8K), or your
native resolution) and supersampling on top. The engine itself goes up to twice your screen resolution per
side: 4K on a 1080p screen, 5K on a 1440p screen, 8K on a 4K screen. It also has MSAA, FXAA, TAA, texture
filters up to 16x anisotropic, sharper shadows, sharpening and a switch for the game's retro filter.
Everything starts at the game's original look. Pictures of what it can do, rendered at 16K:
[What the engine can do](Graphics#what-the-engine-can-do).

### What do render limit 2x and 4x-16x mean?

The render limit is how much bigger than your screen the 3D picture may get, per side. **2x** is what the
engine can do on its own and is safe on every PC. **4x, 8x and 16x** are a beta of the mod that goes
further: much sharper, but extremely demanding. It only matters when the 3D resolution and supersampling
ask for more than twice your screen. See [Render limit: 2x or 4x-16x?](Graphics#render-limit-2x-or-4x-16x).

### Can it go even higher, like 16K?

Yes, as a beta: render limit 4x, 8x or 16x on the [Graphics](Graphics#beta-render-limit) page goes past
the engine's 2x, up to 15360×8640 (16K). That is meant for testing top graphics cards and extremely
demanding. Turn off MSAA and TAA first: they work there too, but need a lot of graphics memory, and if it
runs out the game freezes. If the game does not end cleanly while the beta is on, the next start goes back
to 2x by itself.

### Why can I pick shadow sizes up to 262144 when my graphics card can't do them?

The mod checks at every start how big a texture your card allows (16384 or 32768 on today's cards). If
you pick more, it uses that limit and shows "(MAX)" next to the value, so nothing breaks. The bigger
values are there for graphics cards that allow more one day: they then work without a mod update. See
[Shadow resolution in detail](Graphics#shadow-resolution-in-detail), also for how much graphics memory
each size needs.
### Can I make the game brighter?

Yes. **Brightness** on the SCREEN tab of the [Graphics](Graphics#screen) page makes the 3D scene lighter
(up to 200 %) or darker (down to 50 %). Menus and texts stay as they are.

### Can I limit the frame rate or turn off VSync?

Yes, on the SCREEN tab of the [Graphics](Graphics#screen) page: **VSync** (on, off, adaptive, fast) and
an **FPS limit** from 30 to 240.

### Can I move the shell display or the FPS display?

Yes. On the SCREEN tab of the [Graphics](Graphics#screen) page, **Shell display** and **FPS display** each go
to any corner or to the top or bottom center, independently of each other. If both use the same spot,
the FPS display sits right above the shell display. **Large display** in the main menu still doubles the shell display.

### Why is there no ambient occlusion or field of view setting?

Ambient occlusion (SSAO, SSIL) and screen-space reflections were tested on the game's scenes and change
nothing visible there. The field of view is set by the game itself every frame, so a mod setting would be
overwritten right away.

### Does it work on a 16:10 or ultrawide screen?

Yes. The game always shows a 16:9 picture with black bars on other aspect ratios, and the mod's resolution
values refer to the height of that picture. See [Graphics](Graphics#other-aspect-ratios).

### Why do the colors look stepped (color banding)?

That's the game's own retro filter, a color reduction that is part of its look. You can turn it off on the
[Graphics](Graphics#screen) page (SCREEN tab, retro filter: off). For even smoother dark gradients, also
turn on **debanding** right below it.

### Do the graphics settings affect the leaderboard?

No, and not the achievements either. They only change how the game is drawn on your screen.

### Which game versions are supported?

It was tested with **Buckshot Roulette V2.2.0 (Steam) on Windows**. A game update can break it. If that
happens, remove the mod (setup → **Remove mod**, or `uninstall.bat`) or wait for a mod update, and please
[report it](https://github.com/Rheinwolf/buckshot-roulette-modmenu/issues/new/choose).

### The game crashed or froze. How can I find out why?

Turn on **Debug log** in the mod menu and keep playing. The mod writes everything it does, FPS, stutters
and the game's error lines into `mods\buckshot_modmenu.log` in the game folder, saved line by line, so
nothing is lost in a crash. It keeps up to 128 MB over many sessions. See
[The debug log](Troubleshooting#the-debug-log).

### How do I know the mod is running, and which version I have?

Look at the bottom left of the game's main menu. Since v1.5.0, the mod adds its line right after the
game's version: `V2.2.0 (STEAM) - V1.8.0 MOD MENU LOADED (BY RHEINWOLF)`. The second number is the mod
version. The setup also shows which version is installed when you start it. The line only changes the text on your screen; joining multiplayer lobbies is not affected.

### Does it work on Linux, Steam Deck or Mac?

Not tested. The setup and `install.bat` need Windows. If you try a manual installation under Proton, please share how
it went in [Q&A](https://github.com/Rheinwolf/buckshot-roulette-modmenu/discussions/categories/q-a).

### How do I change the language?

Change it in the game's own settings. The mod follows automatically, also while the game is running.
This wiki is in the same 16 languages: use the language bar at the top of the page. See
[Translations](Translations).

### Can I use another key than F1?

Not from the menu yet. If you're comfortable editing the script, change `const MENU_KEY := KEY_F1` near
the top of `mods\buckshot_modmenu.gd` in the game folder (for example to `KEY_F3`; F2 is the key of the custom item
*shell to the back*). Installing,
updating or repairing the mod again overwrites the change.

### Where are my settings, and how do I reset them?

In `%APPDATA%\Godot\app_userdata\Buckshot Roulette\buckshot_modmenu.cfg`. Close the game and delete the
file to go back to the defaults (only the memory aid on, graphics like the original). For the graphics
alone, click **[ RESET ]** on the graphics page; it resets all three tabs.

### Does it work together with other mods?

If another mod also uses `override.cfg`, both need to be in the same file. The setup and `install.bat` back up an
existing `override.cfg` as `override.cfg.bak`. Add the other mod's `[autoload]` lines back by hand, see
[Manual installation](Installation#manual-installation).

### What does it cost?

Nothing. The mod is free and open source under the
[MIT License](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/LICENSE).

---

Your question isn't here? [Ask in Q&A](https://github.com/Rheinwolf/buckshot-roulette-modmenu/discussions/categories/q-a).
